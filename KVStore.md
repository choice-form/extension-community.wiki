# KV Store

## 介绍

扩展系统为每一个运行的实例提供了一个存储空间，以便开发者可以把扩展运行时的数据保存下来，比如最常见的用户设置等。SDK 通过 `KVStore` 提供访问该存储空间的接口，除了读取和写入以外还可以订阅指定数据的更新，因此还可以实现多人使用同一个扩展实例时，同步保存的设置数据。

## 使用

```ts
const { kvStore } = useSDK()
```

## 方法

<details>
  <summary>
    <code>getStore&lt;Data&gt;(): Promise<{ data: Data }></code>
  </summary>

  `getStore` 方法用于一次性获取保存在 KV Store 的全部数据。如果只想获取一部分数据，可以使用后文的 `get` 方法代替。

  一般来说，`getStore` 使用时机主要是在扩展首次渲染的时候，一次性获取全部的设置然后更新 UI，这是还原或者初始化扩展设置的推荐方式。

  ### 示例：

  假设扩展需要用户选取一张数据表和两个字段并且希望把用户选择的结果保存下来，那么可以设计这样的数据结构来存储：

  ```typescript
  {
    "datasheetId": string | undefined // 初始化时没有任何选中项时即为 undefined
    "fieldIds": string[]
  }
  ```

  那么接下来就要考虑如何在扩展渲染时获取这些设置：

  ```tsx
  const { kvStore } = useSDK()

  // 创建本地状态来同步用户选择的数据表
  const [datasheetId, setDatasheetId] = useState<string>('')

  // 创建本地状态来同步用户选择的字段列表
  const [fieldIds, setFieldIds] = useState<string[]>([])

  // 在组件首次渲染时初始化所有的设置选项
  useEffect(() => {
    void async function getSettings() {
      // 调用 getStore 获取全部设置
      const { data } = await kvStore.getStore<{
        "datasheetId": string | undefined
        "fieldIds": string[]
      }>()

      // 设置在返回的 data 中，通过解构取出
      const { datasheetId, fieldIds } = data

      // 如果存在 datasheetId 的设置就立刻同步给本地状态
      if (datasheetId !== undefined) {
        setDatasheetId(datasheetId)
      }

      // 如果存在 fieldIds 的设置项就立刻同步给本地状态
      if (fieldIds.length > 0) {
        setFieldIds(fieldIds)
      }
    }()
  }, [kvStore]);

  // 至此，datasheetId 和 fieldIds 都已经同步了保存在 KVStore 中的值，如果这些值不存在则会使用本地状态的默认值
  ```

  假如希望在特定条件下重新获取全部设置——比如说在用户切换了不同的数据表时——则可以利用 `useEffect` 的依赖：

  ```tsx
  const { kvStore } = useSDK()
  const workspace = useWorkspace('activeDatasheet') // 订阅 `workspace.activeDatasheet` 更新

  useEffect(() => {
    // ...省略上例中的代码

    // 依赖了 `workspace.activeDatasheet`，因此当用户切换了数据表时就会重新运行这里面的代码
  }, [kvStore, workspace.activeDatasheet])
  ```
</details>

<details>
  <summary>
    <code>get&lt;Data&gt;(query: string): Promise<{ data: Data }></code>
  </summary>

  `get` 方法用于获取保存在 KV Store 的指定数据，入參 `query` 用于指定要获取的数据的键名。
  
  ### 示例：

  例如在 KV Store 保存了 `datasheetId` 和 `fieldIds` 两个设置，如果只需要获取 `fieldIds` 的设置值则可以：

  ```tsx
  // `data` 就是保存在 KV Store 里的 `fieldIds` 的值
  const { data } = await kvStore.get<string[]>('fieldIds')
  ```

  > 注意：`query` 只能是 KV Store 最顶层的键名。
</details>

<details>
  <summary>
    <code>set&lt;Data&gt;(mutations: { query: string; value: unknown }[]): Promise<{ data: Data }></code>
  </summary>

  `set` 方法用于更新保存在 KV Store 的指定数据，入參 `mutations` 是数组，可传入多个待更新的数据实现批量更新。
  
  ### 示例：

  ```tsx
  // 更新单个设置
  kvStore.set([{ query: 'datasheetId', value: 'dtsZJxz7txZZeuswBho' }])

  // 批量更新设置
  kvStore.set([
    { query: 'datasheetId', value: 'dtsZJxz7txZZeuswBho' },
    { query: 'fieldIds', value: ['fldZJx0y9xZZeusdMAY', 'fldZJx1F9xZZeusNkeW'] },
  ])
  ```

  > 注意：`query` 只能是 KV Store 最顶层的键名。
</details>

<details>
  <summary>
    <code>subscribe&lt;Data&gt;(id: string, options: { keys: string[]; callback(data: Data): void })</code>
  </summary>

  `subscribe` 主要用来订阅设置的更新，这常用于在后台监听设置的变化。它的入參分别是：

  - `id`：当前扩展实例的 ID，可以通过 SDK 提供的 `instance.id` 获得
  - `options.keys`：需要订阅的键名，必须是顶层的键名
    - `subscribe` 还允许使用 `['*']` 作为订阅键名，这等价于订阅所有的顶层键名的变化，但这个用法仅适用于订阅，主动调用 `get/set` 是不允许使用 `['*']` 的
  - `options.callback`：当订阅的键名更新时将会触发此回调，回调的入參即为该键名的最新值
  
  ### 示例：
  
  当多个用户同时使用一个扩展实例的时候，可以用 `subscribe` 方法来实现实时的设置同步：

  ```tsx
  const { instance, kvStore } = useSDK()

  useEffect(() => {
    const unsubscribe = kvStore.subscribe<{
      datasheetId: string | undefined;
      fieldIds: string[] }
    >(instance.id, { keys: ['*'], callback(keys, store) {
      // 因为用了 '*'，`store` 等于 kvStore 里保存的全部数据
    }})

    return () => {
      // 不要忘记取消订阅以免内存泄漏
      unsubscribe()
    }
  }, [instance, kvStore])
  ```

  ### 什么情况下适合订阅更新？

  因为每一个扩展实例只有一个 KV Store，如果订阅了其中的一个或多个值，就意味着当多个用户同时使用的时候，任何一个用户的更改都会实时同步给其他的用户。这比较适合希望所有的扩展用户共享相同的设置的场景。

  假如希望不同的用户可以自行决定如何使用扩展，那最简单的办法就是不把用户所做的设置保存在 KV Store 里，只用本地的状态来管理即可。不过这种的方法的缺陷一旦刷新页面则无法还原用户最近的设置。
</details>

## 教程

KV Store 的主要功能是保存运行时用户所做出的设置，通过 API 读取和写入 KV Store 十分简单，但是在实际开发一个功能完备的扩展时，还要考虑很多整合细节，例如：

1. 当扩展实例第一次运行时，如何初始化 KV Store（包括如何提供初始值等）？
2. 如果期望保存在 KV Store 的不止于全局性的设置（比如每个用户或者每个数据表的设置相互隔离），要如何处理？

下面以平台方开发的某扩展为例讲解如何处理上述问题。

### 初始化和同步全局状态

如果扩展需要保存的状态是全局性的——也就是不需要根据条件变化，只反映用户的主动选择——这种场景是相对容易处理的。

需要考虑的第一件事是：这个扩展的规模和复杂性如何？

假如扩展的全部内容可以用一个组件做完，那么后面的工作一般只需要抽取成一个 hook 就足够了。但如果预估下来需要拆分若干个组件来构造，并且需要在不同的组件内访问全局状态的话，hook 可能就不是特别合适，因为 hook 不太适合处理单例对象（singleton object），因此建议采用 Context 来封装全局状态。

接下来做一个假定，扩展需要持有两个全局状态：

1. `datasheetId: string`：扩展需要用户选择一张目标数据表，这是一种很常见的设置，可以通过 KV Store 把用户选择的表 ID 记录下来。
2. `fieldIds: string[]`：扩展需要用户选择一个或多个字段，这里特意设定成数组来演示如何处理复合数据结构（Compound Data Structure）。

#### 创建 Context & Provider

新建 `SettingsContext.tsx`，代码如下：

```tsx
import * as React from 'react';

/**
 * 本地初始状态，会在应用程序初始化时填充 Context。
 * 如果后续 KV Store 有已经保存的状态，则使用 KV Store 的状态覆盖初始状态；
 * 如果后续 KV Store 没有保存的状态，则使用此初始状态来初始化 KV Store。
 */
const initialSettings = {
  datasheetId: '',
  fieldIds: [] as string[],
}

export type Settings = Readonly<typeof initialSettings>

type SettingsKey = keyof Settings

type Action = {
  type: SettingsKey
  value?: Settings[SettingsKey]
}

export const SettingsContext = React.createContext<{ 
  state: Settings
  dispatch: React.Dispatch<Action>
} | null>(null)

function reducer(state: Settings, action: Action) {
  const { type, value } = action
  return { ...state, [type]: value }
}

export function SettingsProvider({ children }: React.PropsWithChildren) {
  const [state, dispatch] = React.useReducer(reducer, initialSettings)

  return (
    <SettingsContext.Provider value={{ state, dispatch }}>
      {children}
    </SettingsContext.Provider>
  )
}
```

#### 创建 `useSettings` hook

新建 `use-settings.ts`，内容如下：

```ts
import { useSDK } from '@choiceform/sdk-js/ui/react';
import { SettingsContext, type Settings } from './SettingsContext'

export function useSettings() {
  const context = React.useContext(SettingsContext)

  if (context === null) {
    throw new Error('useSettings must be used within a SettingsProvider');
  }

  const { kvStore } = useSDK()
  const { state, dispatch } = context

  useEffect(() => {
    (async function () {
      // 从 KV Store 获取持久化的状态并命名为 `store`，倘若不存在则暂时初始化为 `{}`
      const { data: store = {} } = await kvStore.getStore<{
        data: Partial<Settings>
      }>()

      // 从本地状态中遍历所有的键名，开始执行初始化
      for (const key of Object.keys(state)) {
        // 1. 取出本地值和 KV Store 里的值
        const localValue = state[key]
        const storeValue = store[key]

        if (typeof storeValue === 'undefined') {
          // 2. 如果 KV Store 里的值不存在，则用本地值去初始化 KV Store
          await kvStore.set([{ query: key, value: localValue }])
        } else if (localValue !== storeValue) {
          // 3. 反之，若与本地值不相等则用 KV Store 的值覆盖本地完成同步
          dispatch({ type: key, value: storeValue })
        }
      }
    })()
  }, []) // <- 全局状态初始化只需要做一次，无比确保不要添加任何依赖

  const setDatasheetId = async (datasheetId: string = '') => {
    dispatch({ type: 'datasheetId', value: datasheetId })
    await kvStore.set([{ query: 'datasheetId', value: datasheetId }])
  }

  const setFieldIds = async (fieldIds: string[] = []) => {
    dispatch({ type: 'fieldIds', value: fieldIds })
    await kvStore.set([{ query: 'fieldIds', value: fieldIds }])
  }

  /**
   * 返回暴露给组件侧的全部 API
   * 
   * 如果图省事的话也可以直接返回 `return { state, dispatch }`
   * 但这就需要组件侧要负责在更改状态时调用 `kvStore` 进行持久化同步
   * 所以这里封装了两个方法来简化组件侧的调用，详见下文。
   */
  return { state, setDatasheetId, setFieldIds }
}
```

#### 在组件侧读取和设置状态

首先请确保扩展应用的组件侧被 `SettingsProvider` 包裹，否则不能正确读取和设置状态。

打开默认的 `src/main.tsx`，修改为：

```tsx
import { SettingsProvider } from './SettingsContext'
import { MyExtension } from './MyExtension'

export function Main() {
  return (
    <SettingsProvider>
      <MyExtension />
    </SettingsProvider>
  )
}
```

之后就可以在 `MyExtension` 组件，或者其下的任意组件内使用 `useSettings` 了：

```tsx
import { useSettings } from './use-settings'

export function MyExtension() {
  const { state, ...api } = useSettings()

  return (
    <Select
      ...省略其他传參
      onChange=((id) => {
        api.setDatasheetId(id)
      })
    />
  )
}
```

### 初始化和同步隔离状态

这里“隔离状态”的意思指的是扩展会根据给定条件把一套设置状态保存多个实例，当切换条件的时候扩展可以自动同步到匹配的状态。

“给定条件”可以是宿主环境中任意可变的数据，比如说扩展要求针对不同的数据表分别保存一套设置，当用户切换数据表时设置也可以随之更新；又比如说扩展要求针对不同的用户分别保存一套设置，每一位用户都可以保存自己的设置等等。

这一类需求在实现上和全局状态的例子相差不大，其中最重要的差别在于提前想好本地状态的结构是否需要和 KV Store 的结构一致？

设想一个场景，扩展需要为不同的数据表分别保存一套状态，那么实际保存在 KV Store 里的数据可能是这样的：

```
{
  globalSettings: { ... }, // <- 全局设置部分，不会因为数据表变化而不同
  datasheetSettings: { // <- 根据数据表隔离的设置，用数据表 id 做 key 来区分不同的设置
    "datasheet_id_1": { 
       option_1: ...,
       option_2: ...
     },
    "datasheet_id_2": { ... },
    "datasheet_id_3": { ... },
    ...
  }
}
```

但是扩展的本地状态却未必要和 KV Store 上完全一样，这往往取决于扩展是否有需求要同时使用对应多个数据表的设置？

大多数情况下并不需要同时使用多套设置，更常见的情况是随着当前用户选中的数据表变化而切换设置，因此扩展的本地状态完全可以不管作为键名的数据表 ID，只需要值的部分即可。也就是说 `localState` 只需要是：

```ts
const initialState = {
  option1: ...,
  option2: ...,
  ...
}
```

接着在初始化的逻辑中，只需要用当前的条件值去 KV Store 取 `storeValue` 然后和 `localValue` 进行同步即可。比如说数据表 ID 就可以利用 SDK 提供的 `workspace.activeDatasheet.id`

另外一个和全局状态的不同之处在于，全局状态只需要初始化一次，因为状态是全局的，在后续的使用过程中不必关心是否要整体切换。但隔离状态则可能需要监视条件的变化并整体切换到新的设置上去。

那么接着前面的例子，在完成初始化逻辑后还要增加一个根据当前选中的数据表变化而切换设置的逻辑，大致如下：

```tsx
/**
 * 准备一个变量保存上一次切换的数据表 ID，于是在重新渲染时，
 * 如果此变量与 `workspace.activeDatasheet.id` 相同则无需切换配置。
 * 该变量可根据实际情况决定如何设置，可以是一个全局变量，也可以是一个局部状态。
 */
let lastDatasheetId = null // <- 最开始是 null，所以必然会设置一次，相当于初始化

// 之后在 hook 或组件内：
const { activeDatasheet } = useWorkspace(['activeDatasheet'])

useEffect(() => {
  // 先准备好当前的 datasheet id
  const datasheetId = activeDatasheet.id

  if (lastDatasheetId !== datasheetId) { // 确保对同一张表只切换一次设置
    (async function () {
      // 从 KV Store 获取持久化的状态，这里只关心 datasheetSettings
      const { data: { datasheetSettings = {} } = {} } = await kvStore.getStore<{
        data: Partial<{
          datasheetSettings: Record<string, any>
        }>
      }>()

      if (typeof datasheetSettings[datasheetId] === 'undefined') {
        // 如果 KV Store 里没有，说明是首次访问该数据表
        // 具体如何构造设置状态在此就省略了，最终还是得——

        // 设置本地状态
        setLocalSettings(() => ...)

        // 同步 KV Store
        kvStore.set([{ query: `datasheetSettings.${datasheetId}`, value: ... }])
      } else {
        // 反之就只需要用 KV Store 的状态同步本地状态即可
        setLocalSettings(() => datasheetSettings[datasheetId])
      }

      // 最后保存最近同步过的 datasheetId，避免重复切换造成死循环
      lastDatasheetId = datasheetId
    })()
  }
}, [activeDatasheet]) // <- `activeDatasheet` 变化会触发重新切换设置的逻辑
```
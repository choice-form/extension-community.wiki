# `useSelection`

`useSelection` 返回 `Selection` 模型，并且会根据用户当前的操作实时更新 `Selection` 数据。若要查阅 `Selection` 的完整结构，请阅读 [Model - `Selection` 文档](Selection)。

## 导入 `useSelection`

```ts
import { useSelection } from '@choiceform/sdk-js/ui/react
```

## 获取当前选中的活跃单元格

```tsx
const selection = useSelection()
const cell = selection.range?.selectedCell // 如果当前没有任何选中则会是 `undefined`

if (typeof cell !== 'undefined') {
  const {
    fieldId, // 所属字段 ID
    pageIdx, // 所属分页页码
    recordId, // 所属记录 ID
    value, // 数据
  } = cell

  console.log({ fieldId, pageIdx, recordId, value }) // 当选中新的活跃单元格时，这些数据会实时变化
}
```

## 获取活跃单元格所属的记录和关联的字段

```tsx
const selection = useSelection()

if (typeof selection.range !== 'undefined') {
  const {
    fromRecord, // 所属记录
    relatedField, // 关联字段
    selectedCell, // 活跃单元格
  } = selection.range

  console.log({ fromRecord, relatedField, selectedCell }) // 当选中新的活跃单元格时，这些数据会实时变化
}
```

## 选中一个单元格，获取所在行的所有数据以及它们分别关联的字段

这个例子要分两步去实现：

### 第一步、先通过 `workspace.activeDatasheet.fields` 获得所有当前数据表的所有字段

```tsx
const workspace = useWorkspace(['activeDatasheet']) // 切换选中的数据表会刷新 `workspace.activeDatasheet`
const fields = workspace.activeDatasheet.fields // 获取所有的字段
```

### 第二步，获取活跃单元格所属记录的全部数据

```tsx
const selection = useSelection()

if (typeof selection.range !== 'undefined') {
  const { fromRecord } = selection.range
}
```

之后便可以任意组合这两步获得的数据了。例如：假设要遍历记录中所有的数据，并按照“字段名称 - 数据”的格式渲染所有的文本类型字段，则完整的例子如下：

```tsx
function Example() {
  const workspace = useWorkspace(['activeDatasheet'])
  const fields = workspace.activeDatasheet.fields

  const selection = useSelection()
  const values = Object.entries(selection.range?.fromRecord?.cells ?? {}) // 把对象字面量转换成可遍历的数组

  return (
    <div>
      {values.map(([fieldId, value]) => {
        const field = fields[fieldId] // 取出每一个字段的模型数据

        if (field.type === 'text') {
          return (
            <div key={fieldId}>
              {field.name} - {value}
            </div>
          )
        } else return null
      })}
    </div>
  )
}
```

在这个例子中，如果想要让渲染的顺序和数据表中渲染的顺序一致——也就是和字段实际的排序一致，是无法做到的。因为 `selection.range.fromRecord.cells` 是对象字面量，它不能保证数据的顺序，也无法随着数据表中字段的重新排序而更新。

要获得实时更新的字段排序，可以利用 `workspace.orderedFields`。上例可改写成：

```tsx
function Example() {
  const workspace = useWorkspace(['orderedFields']) // 监听字段排序的变化

  const selection = useSelection()
  const cells = selection.range?.fromRecord?.cells // 不再需要转换成数组

  return typeof cells === 'undefined' ? null : (   // 没有选中任何单元格的时候 cells 为 `undefined`
    <div>
      {workspace.orderedFields.map((field) => {
        if (field?.type === 'text') {
          const value = cells[field.id]; // 取出当前字段对应的数据

          return (
            <div key={field.id}>
              {field.name} - {value}
            </div>
          );
        } else return null;
      })}
    </div>
  )
}
```

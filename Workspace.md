# Model - Workspace

<details>
  <summary>
    <code>workspace.name</code>
    <strong>工作空间名称</strong>
  </summary>

  ```tsx
  const workspace = useWorkspace(['name'])
  ```
</details>

<details>
  <summary>
    <code>workspace.themeColor</code>
    <strong>工作空间主题颜色</strong>
  </summary>

  ```tsx
  const workspace = useWorkspace(['themeColor'])
  ```
</details>

<details>
  <summary>
    <code>workspace.activeDatasheet</code>
    <strong>工作空间当前选中的数据表</strong>
  </summary>

  ```tsx
  const workspace = useWorkspace(['activeDatasheet'])
  ```

  关于 `workspace.activeDatasheet` 的详情，请参考 [API - Datasheet](Datasheet)。
</details>

<details>
  <summary>
    <code>workspace.orderedFields</code>
    <strong>工作空间当前选中的数据表中的有序字段列表</strong>
  </summary>

  这个字段列表反应了数据表中字段的当前排序，并且可以通过 `useWorkspace(['orderedFields'])` 实时订阅它的更新。更详细的例子请参考 [`useSelection` 文档](Use-selection)。

  ```tsx
  const workspace = useWorkspace(['orderedFields'])
  ```
</details>
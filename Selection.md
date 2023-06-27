# Model - Selection

选中状态是体现与宿主应用交互的重要手段，SDK 提供了选中单元格、范围、整列以及整行等维度的选中状态数据。这篇文档详细介绍了 `Selection` 模型中所有可用的属性。

如果你需要了解在 React 中如何获得可以实时更新的 `Selection`，请参阅 [`useSelection 文档`](Use-selection)中的介绍和示例。

<details open>
  <summary>
    <code>selection.range</code>
    <strong>选中范围</strong>
  </summary>

  `selection.range` 对象反映了用户在当前数据表中的选中范围，它包含了以下几个属性从不同角度来描述选中范围的数据：

  - `range?.selectedCell`：表示选中范围中当前活跃的单元格。  
  选中范围可以包含多个单元格，但只有一个单元格是处于活跃状态的，在 UI 上它也会以高亮的边线来凸显。包含的属性分别为：
    - `selectedCell.fieldId`：所属字段 ID
    - `selectedCell.pageIdx`：所处分页的页号
    - `selectedCell.recordId`：所属记录 ID
    - `selectedCell.value`：数据值
  - `range?.fromRecord`：活跃单元格所属的记录，其中包含的重要属性有：
    - `fromRecord.cells`：包含了该记录所有数据值的对象字面量，其中键名是字段 ID，键值是数据
    - `fromRecord.id`：记录 ID
    - `fromRecord.datasheetId`：所属数据表 ID
  - `range?.relatedField`：活跃单元格相关的字段，包含属性和 `Field` 模型相同
  - `range?.selectedHash`：以对象字面量表示所有选中的单元格，其结构是：  
  ```
  {
    recordId: { fieldId: value, fieldId: value, ... },
    recordId: { fieldId: value, fieldId: value, ... },
    ...
  }
  ```
  - `range?.selectedList`：以二维数组结构表示所有选中的单元格，其结构是：  
  ```
  [
    [{ fieldId: value }, { fieldId: value }, ...],
    [{ fieldId: value }, { fieldId: value }, ...],
    ...
  ]
  ```
  另外还有 `selectedList.recordIds`，包含了上述数组中一维数据项所关联的记录 ID（一维中的数据项代表选中单元格所处的记录。
</details>

<details>
  <summary>
    <code>selection.columns</code>
    <strong>选中列（字段）</strong>
  </summary>

  `selection.columns` 数组反映了用户在当前数据表中选中的所有列，注意：这里的列是整列选中而不是选中范围的相关列。数组中的每一项都是一个对象字面量，有两个属性：

  - `fieldId`：字段 ID
  - `values`：包含该字段所有数据的数组
</details>

<details>
  <summary>
    <code>selection.rows</code>
    <strong>选中行（记录）</strong>
  </summary>

  `selection.rows` 数组反映了用户在当前数据表中选中的所有行，注意：这里的行是整行选中而不是选中范围的相关行。数组中的每一项都是一个对象字面量，有三个属性：

  - `pageIdx`：该行所处分页页号
  - `recordId`：记录 ID
  - `values`：包含该字段所有数值的对象字面量，其中键名是字段 ID，键值是数据
</details>
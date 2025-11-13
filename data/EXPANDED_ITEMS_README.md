# 物品ID按交互时间扩展功能说明

## 功能概述

新增了两个函数来实现物品ID按交互时间扩展的功能：

1. `expand_items_by_interaction_time()` - 核心扩展函数
2. `save_expanded_item_data()` - 保存扩展后的数据

## 功能说明

### 问题背景

原始数据中，同一个物品（例如 item_id=1）可能在不同时间与不同用户产生交互。现在需要将同一物品的不同交互时间扩展为不同的ID。

### 示例

假设物品1的信息如下：
- **item_id**: 1
- **title**: 'chair'
- **description**: 'chair with armrests'

该物品与三个用户的交互：
- 用户a：2017年5月6日
- 用户b：2017年7月7日
- 用户c：2017年8月9日

### 扩展后的结果

**扩展后的物品字典** (`expanded_item_dict`):
```python
{
    0: {
        'id': 0,
        'text': ['chair', 'chair with armrests'],
        'time': 1494028800  # 2017年5月6日的时间戳
    },
    1: {
        'id': 1,
        'text': ['chair', 'chair with armrests'],
        'time': 1499385600  # 2017年7月7日的时间戳
    },
    2: {
        'id': 2,
        'text': ['chair', 'chair with armrests'],
        'time': 1502236800  # 2017年8月9日的时间戳
    }
}
```

**用户-物品交互字典** (`user_expanded_item_mapping`):
```python
{
    user_a_index: [0],  # 用户a与扩展物品0交互
    user_b_index: [1],  # 用户b与扩展物品1交互
    user_c_index: [2]   # 用户c与扩展物品2交互
}
```

**扩展ID到原始ID的映射** (`original_item_mapping`):
```python
{
    0: 1,  # 扩展物品0对应原始物品1
    1: 1,  # 扩展物品1对应原始物品1
    2: 1   # 扩展物品2对应原始物品1
}
```

## 函数使用方法

### 1. expand_items_by_interaction_time()

```python
expanded_item_dict, user_expanded_item_mapping, original_item_mapping = expand_items_by_interaction_time(
    reviews,         # 评论数据列表
    user2index,      # 用户ID到索引的映射
    item2index,      # 物品ASIN到索引的映射
    metadata,        # 物品元数据列表
    id_title         # 物品ASIN到标题的映射
)
```

**参数说明**:
- `reviews`: 过滤后的评论数据，包含 `reviewerID`, `asin`, `unixReviewTime` 等字段
- `user2index`: 字典，将原始用户ID映射到数字索引
- `item2index`: 字典，将物品ASIN映射到数字索引
- `metadata`: 元数据列表，包含物品的title、description等信息
- `id_title`: 字典，将物品ASIN映射到标题

**返回值**:
- `expanded_item_dict`: 扩展后的物品字典，key是新的expanded_id
- `user_expanded_item_mapping`: 用户与扩展物品的交互关系
- `original_item_mapping`: 扩展ID到原始物品ID的映射

### 2. save_expanded_item_data()

```python
save_expanded_item_data(
    expanded_item_dict,
    user_expanded_item_mapping,
    original_item_mapping,
    output_path,    # 例如: './data'
    dataset_name    # 例如: 'Arts'
)
```

**生成的文件**:
1. `{dataset}.expanded_item.json` - 扩展后的物品字典
2. `{dataset}.user_expanded_item.json` - 用户与扩展物品的交互映射
3. `{dataset}.expanded_to_original.json` - 扩展ID到原始ID的映射

## 运行方式

### 方式1：直接运行主程序（已自动集成）

```bash
python data/amazon18_data_process.py \
    --dataset Arts \
    --metadata_file path/to/meta_Arts.json \
    --reviews_file path/to/Arts_5.json \
    --output_path ./data
```

新功能已经集成到主程序中，运行后会自动生成扩展后的数据文件。

### 方式2：单独使用函数

```python
from amazon18_data_process import expand_items_by_interaction_time, save_expanded_item_data

# 假设已经有了 filtered_reviews, user2index, item2index, metadata, id_title

# 扩展物品
expanded_item_dict, user_expanded_item_mapping, original_item_mapping = expand_items_by_interaction_time(
    filtered_reviews, user2index, item2index, metadata, id_title
)

# 保存结果
save_expanded_item_data(
    expanded_item_dict,
    user_expanded_item_mapping,
    original_item_mapping,
    './data',
    'Arts'
)
```

## 输出示例

运行后会输出类似以下信息：

```
============================================================
Expanding items by interaction time...
============================================================
Expanding items by interaction time: 100%|██████████| 12345/12345
Original items: 1234
Expanded items: 8765
Users with interactions: 567

Example of expanded items:
  Expanded ID 0:
    Text: ['chair', 'chair with armrests']
    Time: 1494028800 (2017-05-06 00:00:00)
    Original Item ID: 1

  Expanded ID 1:
    Text: ['chair', 'chair with armrests']
    Time: 1499385600 (2017-07-07 00:00:00)
    Original Item ID: 1

  Expanded ID 2:
    Text: ['table', 'wooden table']
    Time: 1502236800 (2017-08-09 00:00:00)
    Original Item ID: 5

============================================================
Processing completed!
============================================================
```

## 核心逻辑说明

1. **唯一性保证**: 每个 `(item_asin, timestamp)` 组合会生成唯一的 `expanded_id`
2. **时间顺序**: 按时间戳排序处理，确保扩展ID的时间顺序性
3. **文本复用**: 同一原始物品的所有扩展版本共享相同的 text（title + description）
4. **可追溯性**: 通过 `original_item_mapping` 可以追溯每个扩展ID对应的原始物品

## 注意事项

1. 原有函数 `create_item_features_amazon18_style()` 等没有被修改，保持原样
2. 新功能是在原有数据处理流程之后额外执行的
3. 生成的文件会保存在 `{output_path}/{dataset}/` 目录下
4. 如果同一用户多次与同一物品在相同时间戳交互，会被认为是同一个扩展物品

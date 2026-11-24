---
dataset_info:
  features:
  - name: messages
    list:
    - name: content
      dtype: string
    - name: role
      dtype: string
  - name: ground_truth
    dtype: string
  splits:
  - name: train
    num_bytes: 578246
    num_examples: 225
  download_size: 576173
  dataset_size: 578246
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
---

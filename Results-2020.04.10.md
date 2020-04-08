## Small parameter search
- embedding dim 100
- num epochs 500
- window size 2048
#### Results: Window based / Sample based accuracy
|                |  |               |               |               |               |
|:--------------:|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|
|                | #Heads |               |               |               |               |
| #Layers  |            |       1       |       5       |       10      |       20      |
|                |      1     | 59,6% / 85,4% | 58,3% / 92,7% | 61,7% / 89,3% | 68,3% / 93,0% |
|                |      2     |       -       | 75,0% / 94,5% | 70,0% / 92,2% |       -       |
|                |      3     |       -       | 78,8% / 94,2% | 53,5% / 80,9% |       -       |

## Visualization
- num_encoder_layers:1 
- encoder_number_of_heads:1 
- window_size:2048 
- num_input_features:100
- batch_size:16
![](https://github.com/Fuxxel/transformer_on_crossbar/blob/master/visualization/transformer_model.onnx.svg)

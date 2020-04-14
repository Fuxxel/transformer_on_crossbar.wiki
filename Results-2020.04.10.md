## Small parameter search
- embedding dim 100
- num epochs 500
- window size 2048
#### Results: Window based / Sample based accuracy
|                |  |               |               |               |               |
|:--------------:|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|
|                | #Heads |         1      |       5        |       10        |       20        |
| #Layers  |            |              |              |             |             |
|       1         |           | 59,6% / 85,4% | 58,3% / 92,7% | 61,7% / 89,3% | 68,3% / 93,0% |
|       2         |           | 78,1% / 94,0% | 75,0% / 94,5% | 70,0% / 92,2% |       -       |
|       3         |           | 72,7% / 94,9% | 78,8% / 94,2% | 53,5% / 80,9% |       -       |

## Visualization
- num encoder layers: 1 
- encoder number of heads: 1 
- window size: 2048 
- num input features (embedding dim): 100
- encoder feedforward dimension: 1024
- batch size: 16
- created with: [Netron](https://lutzroeder.github.io/netron/)
![](https://github.com/Fuxxel/transformer_on_crossbar/blob/master/visualization/transformer_model.onnx.svg)

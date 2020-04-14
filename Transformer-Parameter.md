Ich habe mir mal die Anzahl der Modell Parameter für unser Transformer Modell ausgeben lassen und bin auf ein paar Dinge gestoßen. Mit diesen Zielen könnt ihr in der `__init__` Methode des Models euch die Parameter und den Aufbau des Modells ausgeben lassen:

```
self.transformer_encoder = nn.TransformerEncoder(...)
        
pytorch_total_params_trainable = sum(p.numel() for p in self.transformer_encoder.parameters(recurse=True) if p.requires_grad)

print(self.transformer_encoder) # prints the layer structure
print(f"encoder parameters {pytorch_total_params_trainable}")
```

Der Code gibt mir bei einem Head und einem Layer folgendes aus:

Variante 1:
* window size: 100 
* embedding dim: 2048 
* parameters: 452548

Variante 2:
* window size: 2048 
* embedding dim: 100 
* parameters: **17205348**


Mir ist aufgefallen, das in der options.py die erste Variante konfiguriert ist, mit encoder_feedforward_dimension = 2048 und window_size = 100 und im es Wiki im andersherum angegeben ist. 

Das würde bedeuten, wenn der Eintrag in der options.py der richtige ist, dass unser aktuelles Modell rund 0.5 Millionen Parameter hat.

Um auf die Gesamtzahl der Paramter zu kommen müsste man jetzt noch den FF Layer addieren. Der fällt aber nicht ins Gewicht.



2. Ich hab mich gefragt wie die genaue Anzahl der Parameter zustande kommt und hab mal den Aufbau angeschaut:

```
transformerEncoder(
  (layers): ModuleList(
    (0): TransformerEncoderLayer(
      (self_attn): MultiheadAttention(
        (out_proj): Linear(in_features=100, out_features=100, bias=True)
      )
      (linear1): Linear(in_features=100, out_features=2048, bias=True)
      (dropout): Dropout(p=0.1, inplace=False)
      (linear2): Linear(in_features=2048, out_features=100, bias=True)
      (norm1): LayerNorm((100,), eps=1e-05, elementwise_affine=True)
      (norm2): LayerNorm((100,), eps=1e-05, elementwise_affine=True)
      (dropout1): Dropout(p=0.1, inplace=False)
      (dropout2): Dropout(p=0.1, inplace=False)
    )
  )
)
```

Mir ist aufgefallen, das hier zwei Linear Layer drin sind, im Paper ist aber nur einer angegeben. Ich habe mal Googles Tensorflow Implementierung mit der PyTorch Variante versucht zu vergleichen aber mir ist nicht klar, wie oder warum das auf diese weise implementiert wurde. 

[PyTorch Code](https://github.com/pytorch/pytorch/blob/4b3e3d82276218bfe215b86eb3224e3df0037157/torch/nn/modules/transformer.py#L240)

[Googles Code](https://github.com/google-research/bert/blob/eedf5716ce1268e56f0a50264a88cafad334ac61/modeling.py#L857)
 
Paper: https://arxiv.org/pdf/1706.03762.pdf


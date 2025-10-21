# TensorShield XAI Integration

## Overview

TensorShield uses gradient-based importance analysis to selectively protect neural network parameters. Critical layers are secured in the Trusted Execution Environment (TEE) while non-critical layers run in the Rich Execution Environment (REE) for performance optimization.

## XAI Implementation

### Variants

| Variant | Method | Formula |
|---------|--------|---------|
| Standard | Gradient × Update | `Importance = gradient × weight_update` |
| Gradient | Gradient Magnitude | `Importance = |gradient|` |
| Hybrid | Balanced Approach | `α×direct + (1-α)×normalized` |

### Core Functions

The importance calculation uses gradient analysis during training:

```python
def get_protect_layers(train_dataset, target_model, percent, is_random, victim_dir):
    for epoch in range(10):
        for inputs, labels in train_loader:
            outputs = model(inputs)
            loss = loss_function(outputs, labels)
            loss.backward()
            optimizer.step()
            
            for name, param in model.named_parameters():
                if 'weight' in name:
                    current_update = (-optimizer.param_groups[0]['lr'] * param.grad)
                    weight_importance[name].addcmul_(current_update, param.grad)
    
    with open('.importance.txt', 'w') as f:
        f.write(','.join([item[0] for item in sorted_importances]))
    return protect_list
```

## GradCAM Testing

GradCAM visualization was implemented for model interpretability testing:

```python
from pytorch_grad_cam import GradCAM
from pytorch_grad_cam.utils.model_targets import ClassifierOutputTarget

model = torchvision.models.resnet18(pretrained=True)
img = load_and_preprocess_image("bear.jpg")

targets = [ClassifierOutputTarget(43)]  # Class 43 (Bear)
target_layers = [model.layer3[0]]

with GradCAM(model=model, target_layers=target_layers) as cam:
    grayscale_cams = cam(input_tensor=input_tensor, targets=targets)
    cam_image = show_cam_on_image(img, grayscale_cams[0, :], use_rgb=True)
```

## Model Preparation

Selective protection is applied based on XAI importance rankings:

```python
def get_imagenet_pretrainednet(modelname, num_classes=1000, **kwargs):
    protect_layers = get_importance.get_protect_layers(trainset, new_model, protect_percent, False, victim_dir)
    
    for key, param in trained_state_dict.items():
        if key not in protect_layers:
            existing_param.data.copy_(param.data)
        else:
            if channel_percent is not None and channel_importance.__contains__(key):
                channel_importance_list = channel_importance[key]
                channel_importance_list = channel_importance_list[::-1]
                index_list = channel_importance_list[:int(len(channel_importance_list)*(1-channel_percent))]
                
                for i in range(len(index_list)):
                    existing_param.data[index_list[i]].copy_(param.data[index_list[i]])
```

## Embedded Implementation

### Layer Protection Arrays

The XAI analysis results are manually translated to C arrays for embedded execution:

```c
int resnet18_run_tee[] = {2, 6, 8, 9, 11, 12, 14, 27, 28, -1};
int vggbn_run_tee[] = {0, -1};
int resnet50_run_tee[] = {0, 2, 3, 6, 7, 14, 15, 22, 23, 27, 64, 67, 68, -1};
int mobilenetv2_run_tee[] = {64, 65, -1};
```

### Model Loading

```c
void load_weights_upto(network *net, char *filename, int start, int cutoff) {
    for(i = start; i < net->n && i < cutoff; ++i){
        layer l = net->layers[i];
        if (l.dontload) continue;
        
        load_weights_layer(l, fp, transpose);
        
        run_in_tee = 0;
        if (run_demo_idx == 1) {  // ResNet18
            for (int check_idx = 0; check_idx < sizeof(resnet18_run_tee) / sizeof(int); check_idx++) {
                if (resnet18_run_tee[check_idx] == i) {
                    run_in_tee = check_idx + 1;
                    break;
                }
            }
        }
        
        if (run_in_tee > 0){
            comm_load_weights_layer(l, fp, run_in_tee - 1, transpose);
        }
    }
}
```

### Weight Transfer

```c
void transfer_weights_CA(float *vec, int length, int layer_i, char type, int additional) {
    TEEC_Operation op;
    uint32_t origin;
    TEEC_Result res;
    
    int passint[3];
    passint[0] = length;
    passint[1] = layer_i;
    passint[2] = additional;
    
    memset(&op, 0, sizeof(op));
    op.paramTypes = TEEC_PARAM_TYPES(TEEC_MEMREF_TEMP_INPUT, TEEC_MEMREF_TEMP_INPUT, TEEC_VALUE_INPUT, TEEC_NONE);
    
    op.params[0].tmpref.buffer = vec;
    op.params[0].tmpref.size = sizeof(float)*length;
    op.params[1].tmpref.buffer = passint;
    op.params[1].tmpref.size = sizeof(passint);
    op.params[2].value.a = type;
    
    res = TEEC_InvokeCommand(&sess, TRANS_WEI_CMD, &op, &origin);
    if (res != TEEC_SUCCESS)
        errx(1, "TEEC_InvokeCommand(TRANS_WEI) failed 0x%x origin 0x%x", res, origin);
}
```

### TEE Execution

```c
void forward_network_per_layer(float *input, float *base_parameters, float *batch_parameters, layer_info_and_weights *layer_info) {
    if (layer_info->need_input > 0){
        only_one_input = input;
    }
    only_one_net.input = only_one_input;
    
#ifdef DECRYPT
    if (layer_info->weights_length > 0 && layer_info->biases_length > 0) {
        weights_length_array[current_idx_weights++] = layer_info->weights_length;
        weights_length_array[current_idx_weights++] = layer_info->biases_length;
        
        if (layer_info->batch_normalize) {   
            if (layer_info->type == CONVOLUTIONAL_TA || layer_info->type == CONNECTED_TA) {
                weights_length_array[current_idx_weights++] = layer_info->biases_length;
                weights_length_array[current_idx_weights++] = layer_info->biases_length;
                weights_length_array[current_idx_weights++] = layer_info->biases_length;
            }
        }
    }
#endif
    
    switch (layer_info->type) {
    case CONVOLUTIONAL_TA:
        run_conv_layer(layer_info, base_parameters, batch_parameters);
        break;
    case CONNECTED_TA:
        run_connected_layer(layer_info, base_parameters, batch_parameters);
        break;
    case MAXPOOL_TA:
        run_maxpool_layer(layer_info);
        break;
    case SOFTMAX_TA:
        run_softmax_layer(layer_info);
        break;
    default:
        return;
        break;
    }
}
```

## System Flow

```
Python XAI Analysis → .importance.txt → Manual Translation → C Arrays → Model Preparation → Hybrid Model → C Model Loading → Layer Selection → Weight Transfer → TEE Execution
```

### Key Steps

1. **XAI Analysis**: Python calculates importance scores during training
2. **Translation**: Manual conversion from layer names to indices
3. **Model Preparation**: Selective protection based on rankings
4. **Runtime Selection**: C code uses arrays for layer selection
5. **Secure Execution**: Protected layers execute in TEE


### XAI Methods Implemented
1. **Standard Gradient-Based**: `Importance = gradient × update`
2. **Gradient Magnitude-Based**: `Importance = |gradient|`
3. **Hybrid Mean-Based**: `α×direct + (1-α)×normalized`
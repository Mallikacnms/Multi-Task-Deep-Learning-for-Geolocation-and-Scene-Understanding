# Region Classification Model

## Model Architecture
- **Base Model**: EfficientNet-B3 CNN architecture
- **Approach**: Transfer learning with fine-tuning
- **Pre-training**: ImageNet weights used as initialization
- **Classification Head**: Custom classifier with dropout for 15-class region classification

## Preprocessing & Data Augmentation
- Image resizing to 224×224 pixels
- ImageNet normalization (mean/std)
- Training augmentations:
  - Random resized crop (scale 0.8-1.0)
  - Random horizontal flip
  - Random rotation (±15°)
  - Color jittering (brightness, contrast, saturation, hue)
  - Random erasing (p=0.2)

## Training Strategy
- **Optimizer**: AdamW with weight decay (1e-5)
- **Learning Rate**: 1e-4 with ReduceLROnPlateau scheduler
- **Loss Function**: Cross-Entropy with label smoothing (0.1)
- **Early Stopping**: 5 epochs patience based on validation loss
- **Batch Size**: 32

## Innovations
- **Label Smoothing**: Reduces overfitting by preventing model from becoming overconfident
- **Adaptive Learning Rate**: ReduceLROnPlateau scheduler to dynamically adjust learning rate
- **Comprehensive Augmentation Pipeline**: Carefully tuned data augmentation to improve model generalization
- **Robust Error Handling**: Graceful handling of missing images with gray placeholders

## Model Weights
The trained model weights are available at:
[Download Model Weights](https://drive.google.com/file/d/1NcRcPtAkYjwZP3xgdT_hIbd8pzcnixBE/view?usp=sharing)

## Performance
Final validation accuracy: ~XX% (actual performance will depend on your specific training run)
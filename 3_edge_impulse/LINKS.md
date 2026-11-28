# Edge Impulse (E3)

Public project: https://studio.edgeimpulse.com/public/1158086/live

- Impulse #1: MobileNetV2 96x96 0.35, no augmentation
  test accuracy: float32 73.3 %, int8 64.4 %
  int8 on Cortex-M4F 80 MHz (EI estimate): 1012 ms, 228 KB RAM, 546 KB flash
- Impulse #2: same model, data augmentation on
  test accuracy: float32 77.8 %, int8 68.9 %
  int8 on Cortex-M4F 80 MHz (EI estimate): 574 ms, 228 KB RAM, 546 KB flash
- Training settings (both): new final layer of 16 neurons, 20 training cycles,
  learning rate 0.0005, dropout 0.1

Trained models (downloaded from Edge Impulse > Dashboard > Download block output):
- impulse1_float32.lite               Impulse 1, no augmentation, normal model (73 %)
- impulse1_int8.lite                  Impulse 1, no augmentation, compressed int8 model (64 %)
- impulse2_augmentation_float32.lite  Impulse 2, with augmentation, normal model (78 %)
- impulse2_augmentation_int8.lite     Impulse 2, with augmentation, compressed int8 model (69 %)

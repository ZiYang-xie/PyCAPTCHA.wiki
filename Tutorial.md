# PyCAPTCHA Document 📃
🙌  Welcome to the PyCAPTCHA Doc! Here i will teach you how to use PyCAPTCHA  
As you can see, there is many configs that you can modify for your own project, let's have a look.  

```yaml
DATASET:
  DATASET_DIR: './dataset' # Your Dataset Root Path
  TRAINING_DIR: './dataset/train' # Your Training Dataset Path
  TESTING_DIR: './dataset/val' # Your Testing Dataset Path

  TRAINING_DATASET_LEN: 10000 # Your Training Dataset Length
  TESTING__DATASET_LEN: 1000 # Your Testing Dataset Length

  CAPTCHA:
    FONT_DIR: './fonts/font1.ttf'
    IMG_HEIGHT: 60
    IMG_WIDTH: 160
    CLASS_NUM: 36
    CHAR_LEN: 4

SOLVER:
  LR: 5.0e-4
  BATCH_SIZE: 256

LOGGER:
  CHECKPOINT_DIR: './checkpoint'
  LOG_DIR: './logs'
```

The ```DATASET``` field ...TODO
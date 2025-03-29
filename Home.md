This page lists the scripts we ran to generate the results presented in the paper.

## Spark Streaming Experiments

Scripts to reproduce our Spark Streaming experiments are located under `scripts/spark`. The methods below follow the order of Figure 4 in the paper.

### iForest

We ran the following scripts to get our iForest results:

```bash
./evaluate_iforest_grid.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 "." 1 app-settings-rate True 256 64
./evaluate_iforest_grid.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 "." 1 app-settings-rate True 512 64
./evaluate_iforest_grid.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 "." 1 app-settings-rate True 2048 64
./evaluate_iforest_grid.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 "." 1 app-settings-rate True 8192 64
./evaluate_iforest_grid.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 "." 1 app-settings-rate True 32768 64
```

This corresponds to considering the following hyperparameters for the isolation forest method:

- `n_estimators`: [50, 100, 200, 500, 1000]
- `max_samples`: [256, 512, 2048, 8192, 32768]
- `max_features`: 64
- `bootstrap`: False
- `contamination`: "auto"
- `random_state`: 0

### PCA

We ran the following scripts to get our PCA results:

```bash
./evaluate_pca.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 regular_scaling 1 app-settings-rate reconstruction 16
./evaluate_pca.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 regular_scaling 1 app-settings-rate reconstruction 64
./evaluate_pca.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 regular_scaling 1 app-settings-rate reconstruction 128
./evaluate_pca.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 regular_scaling 1 app-settings-rate reconstruction 0.95
./evaluate_pca.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 regular_scaling 1 app-settings-rate reconstruction 0.99
./evaluate_pca.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 regular_scaling 1 app-settings-rate reconstruction -1
```

### Dense AE

We ran the following scripts to get our Dense AE results:

```bash
## Encoding dimension: 16
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 16 -1 -1 0.0 0.0 1e-5 0.01 300 val_loss 100 1.0
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 16 -1 -1 0.0 0.0 3e-5 0.01 300 val_loss 100 1.0
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 16 -1 -1 0.0 0.0 1e-4 0.01 300 val_loss 100 1.0
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 16 -1 -1 0.0 0.0 3e-4 0.01 300 val_loss 100 1.0
# Best LR: 3e-4
./evaluate_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 16 -1 -1 0.0 0.0 3e-4 0.01 300 val_loss 100 1.0

## Encoding dimension: 64
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 64 -1 -1 0.0 0.0 1e-5 0.01 300 val_loss 100 1.0
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 64 -1 -1 0.0 0.0 3e-5 0.01 300 val_loss 100 1.0
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 64 -1 -1 0.0 0.0 1e-4 0.01 300 val_loss 100 1.0
./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 64 -1 -1 0.0 0.0 3e-4 0.01 300 val_loss 100 1.0
# Best LR: 3e-4
./evaluate_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 1 1 app-settings-rate "dense" "" "200" 64 -1 -1 0.0 0.0 3e-4 0.01 300 val_loss 100 1.0
```

### Maha

We ran the following script to get our Maha results:

```bash
./evaluate_pca.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.0 random 7 regular_scaling 1 app-settings-rate mahalanobis -1
```

### Dense VAE

We ran the following scripts to get our Dense VAE results:

```bash
## Encoding dimension: 16
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 16 -1 -1 normal 0.0 0.0 1.0 adamw 1e-5 0.01 1.0 300 val_loss 100 1.0
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 16 -1 -1 normal 0.0 0.0 1.0 adamw 3e-5 0.01 1.0 300 val_loss 100 1.0
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 16 -1 -1 normal 0.0 0.0 1.0 adamw 1e-4 0.01 1.0 300 val_loss 100 1.0
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 16 -1 -1 normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0
# Best LR: 3e-4
./evaluate_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 16 -1 -1 normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0 256 -1

## Encoding dimension: 64
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 64 -1 -1 normal 0.0 0.0 1.0 adamw 1e-5 0.01 1.0 300 val_loss 100 1.0
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 64 -1 -1 normal 0.0 0.0 1.0 adamw 3e-5 0.01 1.0 300 val_loss 100 1.0
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 64 -1 -1 normal 0.0 0.0 1.0 adamw 1e-4 0.01 1.0 300 val_loss 100 1.0
./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 64 -1 -1 normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0
# Best LR: 3e-4
./evaluate_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean app-settings-rate dense "" "" "" False False "200" "200" "" "" "" 64 -1 -1 normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0 256 -1
```

### Dense DSVDD

We ran the following scripts to get our Dense DSVDD results:

```bash
## Encoding dimension: 16
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 16 1.0 linear adamw 1e-6 1e-4 "50" 200 150 val_loss 100 adamw 1e-6 1e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 16 1.0 linear adamw 1e-6 3e-4 "50" 200 150 val_loss 100 adamw 1e-6 3e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 16 1.0 linear adamw 1e-6 1e-5 "50" 200 150 val_loss 100 adamw 1e-6 1e-5 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 16 1.0 linear adamw 1e-6 3e-5 "50" 200 150 val_loss 100 adamw 1e-6 3e-5 "50" 200 150 val_loss 100 True
# Best LR: 1e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "200" 16 1.0 linear adamw 1e-6 1e-4 "50" 200 150 val_loss 100 adamw 1e-6 1e-4 "50" 200 150 val_loss 100 True

## Encoding dimension: 64
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 64 1.0 linear adamw 1e-6 1e-4 "50" 200 150 val_loss 100 adamw 1e-6 1e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 64 1.0 linear adamw 1e-6 3e-4 "50" 200 150 val_loss 100 adamw 1e-6 3e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 64 1.0 linear adamw 1e-6 1e-5 "50" 200 150 val_loss 100 adamw 1e-6 1e-5 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 64 1.0 linear adamw 1e-6 3e-5 "50" 200 150 val_loss 100 adamw 1e-6 3e-5 "50" 200 150 val_loss 100 True
# Best LR: 3e-5
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 1 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 mlp "" "" "" False "200" 64 1.0 linear adamw 1e-6 3e-5 "50" 200 150 val_loss 100 adamw 1e-6 3e-5 "50" 200 150 val_loss 100 True
```

### Dense DIVAD-G

We ran the following scripts to get our Dense DIVAD-G results:

```bash
## Latent dimension: 16, Beta: 1
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean normal -1 -1 -1

## Latent dimension: 64, Beta: 5
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 1e-4
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean normal -1 -1 -1

## Latent dimension: 64, Beta: 1
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 1e-5
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean normal -1 -1 -1

## Latent dimension: 64, Beta: 5
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 1e-4
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense standard 1 -1 -1 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 64 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean normal -1 -1 -1
```

### Dense DIVAD-GM

We ran the following scripts to get our Dense DIVAD-GM results:

```bash
## Latent dimension: 16, K: 8, Beta: 1
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 8 -1 -1

## Latent dimension: 16, K: 8, Beta: 5
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 8 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 16 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 8 -1 -1

## Latent dimension: 32, K: 4, Beta: 1
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 4 -1 -1

## Latent dimension: 32, K: 4, Beta: 5
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 1 1 1 1 mean settings-rate dense gm 1 4 1.0 -1 "" "" "" "200" "64" "" "" "" "200" False False False False -1 -1 False "" "" "" "" "" "" 32 -1 -1 False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 4 -1 -1
```

### Rec AE

We ran the following scripts to get our Rec AE results:

```bash
## Encoding dimension: 64
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 64 tanh gru 0.0 0.0 False dense False 1e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 64 tanh gru 0.0 0.0 False dense False 3e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 64 tanh gru 0.0 0.0 False dense False 1e-5 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 64 tanh gru 0.0 0.0 False dense False 3e-5 0.01 300 val_loss 100 1.0
# Best LR: 1e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 64 tanh gru 0.0 0.0 False dense False 1e-4 0.01 300 val_loss 100 1.0

## Encoding dimension: 128
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 128 tanh gru 0.0 0.0 False dense False 1e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 128 tanh gru 0.0 0.0 False dense False 3e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 128 tanh gru 0.0 0.0 False dense False 1e-5 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 128 tanh gru 0.0 0.0 False dense False 3e-5 0.01 300 val_loss 100 1.0
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_autoencoder.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" 128 tanh gru 0.0 0.0 False dense False 3e-4 0.01 300 val_loss 100 1.0
```

### MSCRED

We ran the following scripts to get our MSCRED results:

```bash
## Number of layers: 3
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 64 128" "8 4 4" "8 4 2" adamw 0.01 1e-5 64 20 val_loss 10
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 64 128" "8 4 4" "8 4 2" adamw 0.01 3e-5 64 20 val_loss 10
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 64 128" "8 4 4" "8 4 2" adamw 0.01 1e-4 64 20 val_loss 10
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 64 128" "8 4 4" "8 4 2" adamw 0.01 3e-4 64 20 val_loss 10
# Best LR: 1e-5
./evaluate_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 64 128" "8 4 4" "8 4 2" adamw 0.01 1e-5 64 20 val_loss 10

## Number of layers: 2
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 128" "8 8" "8 8" adamw 0.01 1e-5 64 20 val_loss 10
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 128" "8 8" "8 8" adamw 0.01 3e-5 64 20 val_loss 10
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 128" "8 8" "8 8" adamw 0.01 1e-4 64 20 val_loss 10
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 128" "8 8" "8 8" adamw 0.01 3e-4 64 20 val_loss 10
# Best LR: 1e-5
./evaluate_mscred.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean app-settings-rate "10 5" "32 128" "8 8" "8 8" adamw 0.01 1e-5 64 20 val_loss 10
```

### TranAD

We ran the following scripts to get our TranAD results:

```bash
## Number of encoder units: 64
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 1e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 3e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 1e-4 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 3e-4 128 300 val_loss 100
# Best LR: 1e-4
CUDA_VISIBLE_DEVICES="" ./evaluate_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 1e-4 128 300 val_loss 100

## Number of encoder units: 128
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 1e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 3e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 1e-4 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 3e-4 128 300 val_loss 100
# Best LR: 1e-4
CUDA_VISIBLE_DEVICES="" ./evaluate_tranad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 1e-4 128 300 val_loss 100
```

### Rec VAE

We ran the following scripts to get our Rec VAE results:

```bash
## Encoding dimension: 64
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 64 tanh gru normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 64 tanh gru normal 0.0 0.0 1.0 adamw 1e-4 0.01 1.0 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 64 tanh gru normal 0.0 0.0 1.0 adamw 1e-5 0.01 1.0 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 64 tanh gru normal 0.0 0.0 1.0 adamw 3e-5 0.01 1.0 300 val_loss 100 1.0
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 64 tanh gru normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0 256 -1

## Encoding dimension: 128
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 128 tanh gru normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 128 tanh gru normal 0.0 0.0 1.0 adamw 1e-4 0.01 1.0 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 128 tanh gru normal 0.0 0.0 1.0 adamw 1e-5 0.01 1.0 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 128 tanh gru normal 0.0 0.0 1.0 adamw 3e-5 0.01 1.0 300 val_loss 100 1.0
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_vae.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling "std" 20 1 1 1 mean app-settings-rate rec "32" "5" "1" False False "64" "64" "474" "5" "1" 128 tanh gru normal 0.0 0.0 1.0 adamw 3e-4 0.01 1.0 300 val_loss 100 1.0 256 -1
``` 

### Omni

We ran the following scripts from the [omni-anomaly](https://github.com/vjb-subs/divad-submission/omni-anomaly) branch to get our Omni results:

```bash
## Encoding dimension: 64
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 64 200 200 True True 1e-4 nf 10 3e-5 20 0.5 10.0 -5 40 64 1024 1
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 64 200 200 True True 1e-4 nf 10 1e-4 20 0.5 10.0 -5 40 64 1024 1
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 64 200 200 True True 1e-4 nf 10 3e-4 20 0.5 10.0 -5 40 64 1024 1
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 64 200 200 True True 1e-4 nf 10 1e-3 20 0.5 10.0 -5 40 64 1024 1
# Best LR: 1e-4
./evaluate_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 64 200 200 True True 1e-4 nf 10 1e-3 20 0.5 10.0 -5 40 64 1024 1

## Encoding dimension: 128
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 128 200 200 True True 1e-4 nf 10 3e-5 20 0.5 10.0 -5 40 64 1024 1
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 128 200 200 True True 1e-4 nf 10 1e-4 20 0.5 10.0 -5 40 64 1024 1
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 128 200 200 True True 1e-4 nf 10 3e-4 20 0.5 10.0 -5 40 64 1024 1
./train_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 128 200 200 True True 1e-4 nf 10 1e-3 20 0.5 10.0 -5 40 64 1024 1
# Best LR: 3e-4
./evaluate_omni_anomaly.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling minmax 20 1 1 1 mean app-settings-rate 128 200 200 True True 1e-4 nf 10 3e-4 20 0.5 10.0 -5 40 64 1024 1
```

### Rec DSVDD

We ran the following scripts to get our Rec DSVDD results:

```bash
## Encoding dimension: 64
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 64 1.0 linear adamw 1e-6 1e-4 "50" 200 150 val_loss 100 adamw 1e-6 1e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 64 1.0 linear adamw 1e-6 3e-4 "50" 200 150 val_loss 100 adamw 1e-6 3e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 64 1.0 linear adamw 1e-6 1e-5 "50" 200 150 val_loss 100 adamw 1e-6 1e-5 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 64 1.0 linear adamw 1e-6 3e-5 "50" 200 150 val_loss 100 adamw 1e-6 3e-5 "50" 200 150 val_loss 100 True
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 64 1.0 linear adamw 1e-6 3e-4 "50" 200 150 val_loss 100 adamw 1e-6 3e-4 "50" 200 150 val_loss 100 True

## Encoding dimension: 128
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 128 1.0 linear adamw 1e-6 1e-4 "50" 200 150 val_loss 100 adamw 1e-6 1e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 128 1.0 linear adamw 1e-6 3e-4 "50" 200 150 val_loss 100 adamw 1e-6 3e-4 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 128 1.0 linear adamw 1e-6 1e-5 "50" 200 150 val_loss 100 adamw 1e-6 1e-5 "50" 200 150 val_loss 100 True
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 128 1.0 linear adamw 1e-6 3e-5 "50" 200 150 val_loss 100 adamw 1e-6 3e-5 "50" 200 150 val_loss 100 True
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_deep_sad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std "yes" 20 1 1 1 mean app-settings-rate 1.0 none -1 True True False 1.0 rec "32" "5" "1" True "64" 128 1.0 linear adamw 1e-6 3e-4 "50" 200 150 val_loss 100 adamw 1e-6 3e-4 "50" 200 150 val_loss 100 True
```

### LSTM-AD

We ran the following scripts to get our LSTM-AD results:

```bash
## Number of LSTM layers: 1
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128" 10 1e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128" 10 3e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128" 10 1e-5 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128" 10 3e-5 0.01 300 val_loss 100 1.0
# Best LR: 1e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128" 10 1e-4 0.01 300 val_loss 100 1.0 features

## Number of LSTM layers: 2
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128 128" 10 1e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128 128" 10 3e-4 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128 128" 10 1e-5 0.01 300 val_loss 100 1.0
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128 128" 10 3e-5 0.01 300 val_loss 100 1.0
# Best LR: 3e-5
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_lstm_ad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling 20 1 1 1 mean app-settings-rate "" "" "" False False lstm "128 128" 10 3e-5 0.01 300 val_loss 100 1.0 features
```

### Rec DIVAD-G

We ran the following scripts to get our Rec DIVAD-G results:

```bash
## Beta: 1
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean normal -1 -1 -1

## Beta: 5
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec standard 1 -1 -1 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean normal -1 -1 -1
```

### Rec DIVAD-GM

We ran the following scripts to get our Rec DIVAD-GM results:

```bash
## Beta: 1
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 8 -1 -1

## Beta: 5
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-4
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_divad.sh weakly -1 "1 2 3 4 5 6 9 10" os_only 0 0 0.2 random 7 regular_scaling std 20 1 1 1 mean settings-rate rec gm 1 8 1.0 -1 "64" "5" "1" "64" "64" "237" "5" "1" "64" False False False False -1 -1 False "" "" "" "" "" "" 32 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 100000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 8 -1 -1
```

## ASD Experiments

Scripts to reproduce our ASD experiments are located under `scripts/asd`.

### TranAD

We ran the following script to get our TranAD results:

```bash
## Number of encoding units: 64 (LR tuning using server 1 as test)
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 1e-4 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 1e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 3e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 3e-4 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw 1e-5 1e-3 128 300 val_loss 100
# Best LR: 1e-3 => setting the following line in `evaluate_all_tranads.sh`:
# ./evaluate_tranad.sh "" "$test_entity" 0.15 regular_scaling minmax 20 1 1 1 mean 64 sigmoid adamw "1e-5" "1e-3" 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_all_tranads.sh 1 2 3 4 5 6 7 8 9 10 11 12

## Number of encoding units: 128 (LR tuning using server 1 as test)
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 1e-4 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 1e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 3e-5 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 3e-4 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_tranad.sh "" "1" 0.15 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw 1e-5 1e-3 128 300 val_loss 100
# Best LR: 1e-3 => setting the following line in `evaluate_all_tranads.sh`:
# ./evaluate_tranad.sh "" "$test_entity" 0.15 regular_scaling minmax 20 1 1 1 mean 128 sigmoid adamw "1e-5" "1e-3" 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_all_tranads.sh 1 2 3 4 5 6 7 8 9 10 11 12
```

### Rec DIVAD-GM 

We ran the following scripts to get our Rec DIVAD-GM results:

```bash
## Beta: 1 (LR tuning using server 1 as test)
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 1000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 1000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 1000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 1000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 3e-5 => setting the following lines in `evaluate_all_divads.sh`:
# ./evaluate_divad.sh "" "$test_entity" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 1000.0 adamw "3e-5" none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
# ./evaluate_divad.sh "" "$test_entity" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 1.0 1.0 100 fixed 1000.0 adamw "3e-5" none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 8 -1 -1
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_all_divads.sh 1 2 3 4 5 6 7 8 9 10 11 12

## Beta: 5 (LR tuning using server 1 as test)
# launched
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 TF_FORCE_GPU_ALLOW_GROWTH=true ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 1000.0 adamw 3e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# launched
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=1 TF_FORCE_GPU_ALLOW_GROWTH=true ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 1000.0 adamw 1e-4 none -1 -1 0.01 1.0 128 300 val_loss 100
# launched
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=2 TF_FORCE_GPU_ALLOW_GROWTH=true ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 1000.0 adamw 1e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
# launched
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=3 TF_FORCE_GPU_ALLOW_GROWTH=true ./train_divad.sh "" "1" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 1000.0 adamw 3e-5 none -1 -1 0.01 1.0 128 300 val_loss 100
# Best LR: 1e-5 => setting the following lines in `evaluate_all_divads.sh`:
# ./evaluate_divad.sh "" "$test_entity" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 1000.0 adamw "1e-5" none -1 -1 0.01 1.0 128 300 val_loss 100 prior_nll_of_mean -1 -1 -1 -1
# ./evaluate_divad.sh "" "$test_entity" 0.15 regular_scaling std 20 1 1 1 mean none rec gm 1 8 1.0 -1 "32" "5" "1" "32" "32" "19" "5" "1" "32" False False False False -1 -1 False "" "" "" "" "" "" 16 gru tanh False False 0.0 0.0 0.0 normal 5.0 5.0 100 fixed 1000.0 adamw "1e-5" none -1 -1 0.01 1.0 128 300 val_loss 100 agg_post_nll_of_mean gm 8 -1 -1
CUDA_DEVICE_ORDER=PCI_BUS_ID CUDA_VISIBLE_DEVICES=0 ./evaluate_all_divads.sh 1 2 3 4 5 6 7 8 9 10 11 12
```
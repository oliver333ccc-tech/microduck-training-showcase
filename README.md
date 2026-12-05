# MicroDuck training showcase

- [Original Colab training results](https://oliver333ccc-tech.github.io/microduck-training-showcase/)
- [Straight-line fine-tune comparison](https://oliver333ccc-tech.github.io/microduck-training-showcase/straight_finetune.html)

The fine-tune resumes checkpoint `model_999.pt` for 1000 iterations and adds a penalty for lateral velocity and yaw-rate tracking error under near-straight commands. One paired MuJoCo rollout shows improved recent lateral/yaw velocity, but the accumulated lateral drift is still larger after fine-tuning. This is not a hardware evaluation.

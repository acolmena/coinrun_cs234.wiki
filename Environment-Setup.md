# 1) Clone repo
* `git clone https://github.com/openai/coinrun.git`

* `cd coinrun`

# 2) Build image
* (On Apple Silicon Macs, add --platform linux/amd64)
`docker build -t coinrun .`

* Apple Silicon alternative:
` docker build --platform linux/amd64 -t coinrun .`

# 3) Smoke test the environment
* `docker run --rm coinrun python -m coinrun.random_agent`
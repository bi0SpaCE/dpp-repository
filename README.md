# dpp-repository

Digital Product Passport (DPP) Repository - component of bi0SpaCE

Allows to host DPPs based on AAS and expose them over the DPP endpoint (/v1/dpps).

## Usage

Download and run the docker image:

```sh
docker pull ghcr.io/bi0space/dpp-repository:latest
docker run -p 443:443 -v ./config.json:/app/config.json ghcr.io/bi0space/dpp-repository:latest
```

### DIY:

Requirements: `docker`.

Build the docker image:

```sh

# Replace the ARTIFACT_FILE name with the actual file name inside the target directory:
docker build -t dpp-repository:latest .
```

Run the image:

```sh
docker run -p 443:443 -v ./config.json:/app/config.json dpp-repository:latest
```
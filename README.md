# Digital Product Passport (DPP) Repository

Digital Product Passport (DPP) Repository - a component of the bi0SpaCE system.

Allows to host DPPs based on Asset Administration Shells (AAS) and expose them over the DPP endpoint (/v1/dpps) according to version 3.2 of the IDTA-01002 (API) Specification. It can be found [here](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/annex/dpp.html#_http_api_mapping).

## Usage

Requirements: `docker`.

### Pre-built (recommended):

Download and run the docker image:

```sh
docker pull ghcr.io/bi0space/dpp-repository:latest
docker run -p 443:443 ghcr.io/bi0space/dpp-repository:latest
```

### DIY:

Build and run the docker image:

```sh
docker build -t dpp-repository:latest .
docker run -p 443:443 -v ./config.json:/app/config.json dpp-repository:latest
```

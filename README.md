# Digital Product Passport (DPP) Repository

Digital Product Passport (DPP) Repository - a component of the bi0SpaCE system.

Allows to host DPPs based on Asset Administration Shells (AAS) and expose them over the AAS and DPP (/api/v3.1/v1/dpps/{id}) endpoints according to version 3.2 of the IDTA-01002 (API) Specification. The DPP-specific API can be found [here](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/annex/dpp.html#_http_api_mapping).

An AAS-backed DPP requires a Shell with a DPPMetadata submodel and content submodels. Details can be found [here](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/annex/dpp.html#_dpp_composition_from_aas_infrastructure)

## Usage

Requirements: `docker`.

> [!NOTE]
> Pulling docker images from the GitHub container registry (`ghcr.io`) requires a GitHub token with the `read:packages` attribute: [create one](https://github.com/settings/tokens)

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
docker run -p 443:443 dpp-repository:latest
```

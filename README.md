# Public Colab launcher

This repository contains only the launcher notebook and setup instructions. The
animation pipeline remains in the private
[`tomtudu333/youtubeContentCreation`](https://github.com/tomtudu333/youtubeContentCreation)
repository and is fetched at runtime.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/simonjames1537-cloud/youtubeContentCreation-colab-launcher/blob/main/pipeline_colab.ipynb)

## Setup

1. Create a fine-grained GitHub token scoped to the private
   `tomtudu333/youtubeContentCreation` repository with **Contents: read-only**
   permission.
2. In Colab's Secrets panel, add it as `GITHUB_READ_TOKEN` and enable notebook
   access to that secret.
3. Open the notebook using the button above, connect to a runtime, and run the
   cells.

The token is not included in this repository or notebook. The launcher fetches
only `tools/animation2d_colab/` from the private repository; it does not clone
the repository or publish its source files.

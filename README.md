# Public Colab launcher

This repository contains only launcher notebooks and setup instructions. The
implementation remains in the private
[`tomtudu333/youtubeContentCreation`](https://github.com/tomtudu333/youtubeContentCreation)
repository and is fetched at runtime.

| Prototype | Colab |
|---|---|
| Option A — keyframes + interpolation | [Open in Colab](https://colab.research.google.com/github/simonjames1537-cloud/youtubeContentCreation-colab-launcher/blob/main/pipeline_colab.ipynb) |
| Option B — AnimateDiff + Canny ControlNet | [Open in Colab](https://colab.research.google.com/github/simonjames1537-cloud/youtubeContentCreation-colab-launcher/blob/main/option_b_animatediff_controlnet.ipynb) |

## Setup

1. Create a fine-grained GitHub token scoped to the private
   `tomtudu333/youtubeContentCreation` repository with **Contents: read-only**
   permission.
2. In Colab's Secrets panel, add it as `GITHUB_READ_TOKEN` and enable notebook
   access to that secret.
3. Open the desired notebook using the button above, connect to a runtime, and run the
   cells.

Option B requires a CUDA GPU runtime (T4 recommended); its notebook stops with
setup guidance if CUDA is unavailable. Option A's CPU smoke path remains separate.

The token is not included in this repository or notebooks. Option A fetches only
`tools/animation2d_colab/`; Option B fetches its dedicated runner. Neither launcher
clones or publishes the private source repository.

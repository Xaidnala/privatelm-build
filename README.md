# PrivateLM cluster build

Builds the PrivateLM 1.0.7-cluster APK from orailnoor/cross-platform-llm-client with GitHub Actions.

## Patches
- `01-more-models.patch`: more Hugging Face models in the catalogue.
- `02-storyhub-link.patch`: Server screen › StoryHub. Connects this phone (or the cluster's master phone) to a
  StoryHub site with StoryHub's key, so StoryHub writes chapters with the model loaded here. The phone connects
  out to StoryHub, so no port forwarding is needed.

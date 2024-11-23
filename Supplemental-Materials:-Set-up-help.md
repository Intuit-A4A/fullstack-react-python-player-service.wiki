# Supplemental Materials: Set up help

## Alternative set up instructions

### Podman instructions as an alternative to docker

If for some reason you are not able to use docker, [podman](https://podman.io/) can be used as an alternative.
```
// Pull Ollama image
podman pull ollama/ollama

// Run Ollama on port 11434
podman run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

// download tinyllama model 
podman exec -it ollama ollama run tinyllama

// Stop Ollama
podman stop ollama

// Remove Ollama container
podman rm ollama
```
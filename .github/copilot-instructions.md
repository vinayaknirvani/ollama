# Ollama Copilot Instructions

## Project Overview

Ollama is a Go application for running large language models locally. It provides a REST API server, CLI client, and supports multiple inference backends (llama.cpp via CGO, Metal on macOS, CUDA, ROCm, Vulkan).

## Architecture

```
cmd/          → CLI commands (cobra-based), entry point in main.go
server/       → HTTP API server (gin framework), scheduler, model management
api/          → Public Go client library and API types
llm/          → LlamaServer interface - manages runner process lifecycle
runner/       → Inference runners (llamarunner for llama.cpp, ollamarunner for native Go)
model/        → Native Go model implementations in model/models/
ml/           → ML backend abstraction (ml.Backend, ml.Tensor interfaces)
convert/      → Model format conversion (SafeTensors/PyTorch → GGUF)
llama/        → Vendored llama.cpp with Go bindings via CGO
openai/       → OpenAI API compatibility layer
parser/       → Modelfile parsing
discover/     → GPU/hardware detection
envconfig/    → Environment variable configuration (OLLAMA_* vars)
```

## Build & Development

```bash
# Simple build (Apple Silicon - Metal built-in)
go run . serve

# Build with GPU acceleration (Linux/Windows/Intel Mac)
cmake -B build && cmake --build build
go run . serve

# Run tests
go test ./...

# Integration tests (requires built binary at repo root)
go build . && go test -tags=integration ./integration/...

# Clear CGO cache if native code changes cause issues
go clean -cache
```

## Key Conventions

### Commit Messages
Format: `<package>: <short description>` (lowercase continuation of "This changes Ollama to...")
```
llm/backend/mlx: support the llama architecture
server: fix context window calculation
```

### Code Patterns

**Model Registration** - Models self-register in `model/models/` via init():
```go
func init() {
    model.Register("llama", func(c fs.Config) (model.Model, error) { ... })
}
```

**API Types** - Define in `api/types.go`, use `json` tags, maintain backward compatibility

**Environment Config** - Use `envconfig.Var("OLLAMA_*")` pattern in `envconfig/`

**Error Handling** - Define sentinel errors, wrap with context:
```go
var ErrModelNotFound = errors.New("model not found")
return fmt.Errorf("loading model: %w", err)
```

### Testing
- Unit tests: `*_test.go` alongside implementation
- Integration tests: `integration/` directory with build tags (`-tags=integration,models`)
- Test behavior, not implementation
- Use `OLLAMA_TEST_EXISTING` to test against running server

### Vendored llama.cpp
The `llama/` directory vendors llama.cpp. To modify:
```bash
make -f Makefile.sync clean apply-patches  # Setup vendor dir
# Make changes in llama/vendor/
make -f Makefile.sync format-patches sync   # Generate patches
```

## Adding New Model Architectures

1. **Conversion** - Add `convert/convert_<arch>.go` implementing tensor mapping
2. **Native Runner** - Add `model/models/<arch>/` with model implementation
3. **Register** - Import in `model/models/models.go`

## API Endpoints

Server routes in `server/routes.go`:
- `POST /api/generate` - Text generation
- `POST /api/chat` - Chat completion
- `POST /api/embed` - Embeddings
- `POST /api/create` - Create model from Modelfile
- OpenAI-compatible: `/v1/chat/completions`, `/v1/embeddings`

## Important Files

- [server/sched.go](server/sched.go) - Model scheduling and GPU allocation
- [server/model.go](server/model.go) - Model loading from blob store
- [llm/server.go](llm/server.go) - Runner process management
- [types/model/name.go](types/model/name.go) - Model name parsing (host/namespace/model:tag)
- [envconfig/config.go](envconfig/config.go) - Environment configuration

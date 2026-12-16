# Console - local development make targets.

GO   ?= go
BIN  ?= console
PORT ?= :8090

.PHONY: help build run fmt vet test clean

help: ## Show available targets
	@grep -E '^[a-zA-Z_-]+:.*?## ' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-18s\033[0m %s\n", $$1, $$2}'

build: ## Compile the console gateway binary
	$(GO) build -o $(BIN) ./cmd/console
	$(GO) build ./...

run: ## Run the console gateway (serves console/web/console; build web/ first)
	CONSOLE_ADDR=$(PORT) $(GO) run ./cmd/console

fmt: ## Format all Go sources
	$(GO) fmt ./...

vet: ## Static analysis
	$(GO) vet ./...

test: ## Unit tests (none yet; verifies packages compile and pass)
	$(GO) test ./...

clean: ## Remove the local binary
	rm -f $(BIN)

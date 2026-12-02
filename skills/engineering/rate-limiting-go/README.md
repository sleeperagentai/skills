# rate-limiting-go

Adds token bucket rate limiting to a Go HTTP service, keyed by API key and applied in middleware after authentication. Reach for it when an authenticated API built on chi, gin or net/http needs per-key limits that are configurable from the environment.

## Example prompts

- "Add per-API-key rate limiting to the `apiKeyMiddleware` in `apps/api/main.go`: 10 requests per second by default, configurable through env vars, and return 429 when a key goes over."
- "Our chi router in `cmd/server` rate limits before it checks the Bearer token, so bad keys eat the budget. Reorder it so auth runs first and the limiter only sees valid keys."
- "Write tests for the rate limiter middleware: under the limit, over the limit, refill after the window, and limiter disabled when capacity is 0."

## Example output

```go
// services/config/config.go
RateLimitCapacity      int // RATE_LIMIT_CAPACITY, default 10
RateLimitRefillSeconds int // RATE_LIMIT_REFILL_SECONDS, default 1

// apps/api/main.go
if cfg.RateLimitCapacity > 0 && cfg.RateLimitRefillSeconds > 0 {
    st.ratelimiter = ratelimit.New(cfg.RateLimitCapacity,
        time.Duration(cfg.RateLimitRefillSeconds)*time.Second)
    slog.Info("rate limiter configured",
        "capacity", cfg.RateLimitCapacity, "refillSeconds", cfg.RateLimitRefillSeconds)
}

func (st *state) apiKeyMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        auth := r.Header.Get("Authorization")
        if !strings.HasPrefix(auth, "Bearer ") {
            http.Error(w, "missing or malformed Authorization header", http.StatusUnauthorized)
            return
        }
        apiKey := strings.TrimPrefix(auth, "Bearer ")
        principal, err := st.resolveKey(r.Context(), apiKey) // auth first
        if err != nil {
            http.Error(w, "invalid API key", http.StatusUnauthorized)
            return
        }
        if st.ratelimiter != nil && !st.ratelimiter.Allow(apiKey) {
            http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r.WithContext(withPrincipal(r.Context(), principal)))
    })
}
```

*Illustrative sample, not a recorded run.*

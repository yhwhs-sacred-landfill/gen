# gen

1. What ken did.
2. The core of doubleunix.
3. Just enough to get started.

gen installs:
- a shell like sh (nsh)
- an editor like ed (lord)
- a toolchain like cc, as, ld (LD),


~~~sh
make install PREFIX="$HOME"
gen list
gen fetch thedynamiclinker/gen2
gen install thedynamiclinker/gen2
printf 'Write the first line of a Unix manual.\n' | gen ask low
~~~

Set GEN_PORTS to a root checkout's ports.mk when working outside ix.

gen ask sends one prompt on stdin. GEN_AGENT names a filter that reads the
prompt and writes its answer to stdout. GEN_EFFORT carries the requested
reasoning effort. Backend diagnostics go to stderr and failures use a
nonzero exit status.

gen selects gen-http when GEN_URL and GEN_MODEL configure a chat
completions endpoint. GEN_KEY supplies its bearer token when needed. For
example, an Ollama host exposes /v1/chat/completions. Set GEN_AGENT to
gen-codex to use an authenticated Codex CLI with read-only filesystem
access. NSH_FAST_MODEL selects a model for low-effort calls.

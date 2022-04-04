### How do I install Smap?
1. [Install "golang"](https://go.dev/doc/install)
2. Install Smap with: `go install -v github.com/s0md3v/smap/cmd/smap@latest`
3. Verify the installation by typing `smap` in your terminal
4. If you are on linux and get a `smap not found` error, add the following line anywhere in the `~/.profile` file

```
export PATH=$PATH:/usr/local/go/bin
```

If this doesn't work, it means you are doing something wrong. It's up to you to find what you are doing wrong by looking using [Google](https://google.com).
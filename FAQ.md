### How do I install Smap?
1. [Install "golang"](https://go.dev/doc/install)
2. Verify the installation by typing `smap` in your terminal
3. If you are on linux and get a `smap not found` error, add the following line anywhere in the `~/.profile` file

```
export PATH=$PATH:/usr/local/go/bin
```

If this doesn't work either, replace `/usr/local/go/` with the directory where `go` is installed in your system.\
If nothing works, it's up to you to find what you are doing wrong by looking using [Google](https://github.com).
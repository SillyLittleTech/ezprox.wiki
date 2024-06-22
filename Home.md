# EZPROX
EZPROX is a simple proxy solution with minimal UI

## Usage
By default, URLs are served on the root [`/`](https://prox.sillylittle.tech) using [`go.sillylittle.tech/bare/`](https://go.sillylittle.tech/bare/) as the bare server. \
`https:/` is converted to `https://` in [`vercel.json`](https://github.com/dswan36/ezprox/blob/main/vercel.json) due to some browser limitations
## Technical Details
### URL Encoding 
URLs are not encoded, so they can simply be put into the URL and served. \
Due to how this tool is designed, it can sometimes be unstable due to the `/` prefix covering some important server tools.
### OSS Used
https://github.com/titaniumnetwork-dev/Ultraviolet \
https://github.com/tomphttp/bare-server-node \
https://github.com/liriliri/eruda
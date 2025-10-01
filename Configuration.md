# Configuration

## Storage Providers

To use GalleryLu, select one of the supported methods to connect to your preferred storage provider. If you're new to FileLu, consider signing up using the author's [referral link](https://filelu.com/5155514948.html) to get started.

### FileLu S5

GalleryLu supports direct image access from your FileLu account using the [FileLu S5 Object Storage API](https://filelu.com/pages/s5-object-storage/), which is compatible with AWS S3. To enable this feature, go to your [FileLu Account](https://filelu.com/account/) settings and activate the `S5 Object Storage (S3-Compatible)` option. Then, copy your `S5 Access Key` and `S5 Secret Key` into GalleryLu.

### FileLu Developer API

GalleryLu also supports image access through the [FileLu Developer API](https://filelu.com/pages/api/). However, due to [CORS restrictions](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS/Errors), where the FileLu server sets the origin to its own domain, modern browsers will block direct requests, preventing GalleryLu from displaying your images. To bypass this limitation, GalleryLu uses [Vercel Rewrites](https://vercel.com/docs/rewrites) as a proxy layer to relay files between FileLu and the browser. If proxying through a third-party service raises **privacy concerns**, consider using the [FileLu S5](#filelu-s5) integration instead.

### AWS S3 Compatible

GalleryLu supports image hosting on any AWS S3-compatible storage service. To configure access, provide the following credentials from your storage provider:
* Host name
* Region (if required)
* Access ID
* Secret Key

Ensure that your provider's CORS settings allow GalleryLu to retrieve images by including:
* Access-Control-Allow-Origin: https://gallerylu.vercel.app
* Access-Control-Allow-Methods: GET, DELETE, HEAD

Depending on your provider, the URL format may follow either the **Virtual Host** or **Path** style convention. Confirm the correct format with your provider and use the appropriate host name:

* Virtual Host style: `[your-bucket-name].s3.your-provider.com`
* Path style: `s3.your-provider.com`

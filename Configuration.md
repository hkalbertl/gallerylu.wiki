# Storage Providers

To use GalleryLu, select one of the supported methods to connect to your preferred storage provider. If you're new to FileLu, consider signing up using the author's [referral link](https://filelu.com/5155514948.html) to get started.

## FileLu S5

GalleryLu supports direct image access from your FileLu account using the [FileLu S5 Object Storage API](https://filelu.com/pages/s5-object-storage/), which is compatible with AWS S3. To enable this feature, go to your [FileLu Account](https://filelu.com/account/) settings and activate the `S5 Object Storage (S3-Compatible)` option. Then, copy your `S5 Access Key` and `S5 Secret Key` into GalleryLu.

<img alt="gallerylu-s5" src="https://github.com/user-attachments/assets/25743cda-c1df-402d-b9a5-e1c31d7f16d7" />

## FileLu Developer API

GalleryLu supports image access through the [FileLu Developer API](https://filelu.com/pages/api/). Unencrypted images can be displayed directly.

However, encrypted images are subject to [CORS restrictions](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS/Errors)—since the FileLu server sets the origin to its own domain, modern browsers block direct requests, preventing GalleryLu from rendering them. To work around this, GalleryLu uses [Vercel Rewrites](https://vercel.com/docs/rewrites) as a proxy layer to relay files between FileLu and the browser. Since the image data passed through the proxy is encrypted, Vercel **cannot** view or access the contents of your images.

If routing files through a third-party service raises **privacy concerns**, consider using the [FileLu S5](#filelu-s5) integration instead.

<img alt="gallerylu-dev" src="https://github.com/user-attachments/assets/1081c4d9-4610-4f5a-b6ec-253b8d6e8e73" />

## AWS S3 Compatible

GalleryLu supports image hosting on any AWS S3-compatible storage service. To configure access, provide the following credentials from your storage provider:
* Host name
* Region (if required)
* Access ID
* Secret Key

Ensure that your provider's CORS settings allow GalleryLu to retrieve images by including:
* **Access-Control-Allow-Origin**: https://gallerylu.vercel.app
* **Access-Control-Allow-Methods**: GET, DELETE, HEAD

Depending on your provider, the URL format may follow either the [Virtual Host style](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html#virtual-hosted-style-access) or [Path style](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html#path-style-access) style convention. Confirm the correct format with your provider and use the appropriate host name:

* **Virtual Host style**: `[your-bucket-name].s3.your-provider.com`
* **Path style**: `s3.your-provider.com`

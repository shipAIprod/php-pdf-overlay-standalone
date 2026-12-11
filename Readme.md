The package will include:

- PDF overlay functionality: add text, images, logos, and signatures.
- Bundled PHP dependencies.
- A sample `index.php` application.
- A sample PDF and image.
- Windows and Linux installation instructions.
- A reusable PHP class for your own applications.

I'll target PHP 8.2 and make the package platform-independent wherever possible.

**PHP PDF Overlay Package**

Package created

# **PHP 8.2+**

Windows 64-bit and Linux · tc-lib-pdf 8.x

Includes:

- PHP overlay service
- Text and image overlay examples
- Composer configuration
- Windows build script
- Linux build script
- Installation documentation

Download PHP PDF Overlay Package

## **Important: one-time dependency build**

There is one limitation: I could create and syntax-check the package, but this environment cannot download Composer dependencies. Therefore, the ZIP currently contains a dependency-build package, not the completed `vendor` directory.

To produce the final standalone ZIP:

**Windows build machine**

1. Install PHP 8.2+ and Composer.
2. Extract the downloaded ZIP.
3. Run `build-release.bat`.
4. It generates `php-pdf-overlay-standalone.zip`, including Composer dependencies and generated fonts.

Afterward, you can deploy that final ZIP to Windows or Linux servers without Composer.

## **How to use it**

Edit `overlays.json` to specify the text and image positions:

```
[
  {
    "page": 1,
    "type": "text",
    "x": 25,
    "y": 35,
    "text": "APPROVED",
    "fontSize": 16
  },
  {
    "page": 1,
    "type": "image",
    "x": 25,
    "y": 55,
    "width": 35,
    "height": 18,
    "file": "logo.png"
  }
]
```

Run:

```
php run.php
```

The output will be `storage/edited.pdf`.

**Technical notes:** tc-lib-pdf supports importing existing PDF pages natively, so FPDI is not required.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1

&#x20;Password-protected PDFs and preservation of original digital signatures have limitations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



The PHP source passed syntax checks, but the full PDF integration still needs testing after dependencies are built.
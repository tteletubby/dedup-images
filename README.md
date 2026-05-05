# dedup-images

A simple shell script that finds and removes duplicate images of any format from a directory and its subdirectories.

## How it works

Uses MD5 hashing to detect true duplicates — catches renamed copies, not just files with the same name. The first found copy of each image is kept, the rest are deleted.

## Supported formats

`jpg` `jpeg` `png` `gif` `webp` `bmp` `tiff` `heic` `heif` `avif` `svg` `ico` `raw` `cr2` `nef` `arw`

## Usage

Place `dedup_images.sh` in the folder you want to scan, then run:

```bash
bash dedup_images.sh
```

The script will show you every duplicate and its original before asking for confirmation. Nothing is deleted without your approval.

## Requirements

- Bash
- `md5sum` (pre-installed on most Linux distros)

# Study Notes Library

This folder contains public PDF study notes. Organize notes into class/subject folders, for example:

```text
notes/
  Class-10/
    AI/
      Unit-1.pdf
    Science/
      Biology.pdf
```

You can add PDFs by committing them to GitHub, or by signing into `/admin` and uploading through the Admin Dashboard. The admin upload uses the GitHub Contents API to commit files into this folder. Configure `ADMIN_ID`, `ADMIN_PASSWORD`, `GITHUB_TOKEN`, `GITHUB_REPO` (`owner/repository`) and optionally `GITHUB_BRANCH` in your hosting environment.

Only PDF files are shown in the public Notes Library. Files committed here are public if the repository is public; do not upload private student records or copyrighted material you do not have permission to share.

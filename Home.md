# [Test Viewer for GitHub](https://test-viewer.wazzaps.net)

This website allows you to view test results of GitHub Actions runs straight out of your artifacts

## Getting Started

### Export test results to an artifact in your CI

Configure your test runner to export test results in junit.xml format, and save it in an artifact.

Currently we only display workflows that have "test" in their workflow path, e.g. `.github/workflows/tests.yaml`, this limitation may be lifted in the future.

Make sure the artifact name contains "test-results".

```yaml
- name: Run tests
  run: pytest --junit-xml=test-results.xml

- name: Save test results
  if: always()
  uses: actions/upload-artifact@4
  with:
    name: the-test-results  # <-- IMPORTANT: Make sure the name includes "test-results"
    path: test-results.xml
```

### Install our GitHub App

Visit [the app page](https://github.com/apps/test-viewer-for-github) and install the app for yourself and any organizations you want to view

<img src="https://github.com/user-attachments/assets/49204c2d-6092-437a-b0d2-f693c23a2fe2" title="Installing our GitHub App" width="600">

### Login to [the app](https://test-viewer.wazzaps.net)

<img src="https://github.com/user-attachments/assets/c171df30-9f41-48b4-96b6-93deb467db59" title="Login screen" width="600">

### Select your repository

<img src="https://github.com/user-attachments/assets/f98d586a-6fb2-4f0d-9b95-cb5b6fcb1da7" title="Repo selection" width="800">

### Profit!

<img src="https://github.com/user-attachments/assets/97034e6c-456d-448c-b0bd-de49cbd75a4c" title="Test results view" width="800">






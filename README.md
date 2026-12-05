# Ashkbiz Danehkar — JSON Resume

Public academic and professional résumé of Ashkbiz (Ash) Danehkar, Scientist (Astronomy), in the [JSON Resume](https://jsonresume.org/) format. The résumé retains the Kendall theme and complements the full academic CV.

- [Rendered résumé](https://jsonresume.org/@danehkar)
- [Academic website and CV](https://danehkar.net/cv/)
- [Scientific software portfolio](https://danehkar.github.io/)
- [Complete publications list](https://danehkar.net/publications/refereed-papers/)
- [Public résumé Gist](https://gist.github.com/danehkar/5c8f552409fd955b86da8c781798af21)

## Update the résumé

Edit `resume.json` in this repository. This is the source of truth for the published Gist. The file contains public information only; do not add private contact details or credentials.

Validate JSON syntax before committing:

```sh
python3 -m json.tool resume.json > /dev/null
# Or, with Node.js installed:
npm test
```

For field definitions and full schema validation, see the [JSON Resume schema](https://jsonresume.org/schema). No local package installation or build step is needed for the Gist-based publishing workflow.

## Publish to JSON Resume

The GitHub Actions workflow `.github/workflows/gist.yml` publishes `resume.json` to the existing Gist when the file or workflow changes on `main`. It also supports manual runs from `main`.

1. Ensure the repository Actions secret `TOKEN` contains a GitHub token authorized to edit the existing Gist. Never commit the token to the repository.
2. Commit and push the updated `resume.json` to `main`.
3. Check the **Update Resume Gist** workflow under the repository's Actions tab.
4. Confirm the Gist and rendered résumé show the updated information. The public renderer may cache content or omit sections not supported by the Kendall theme.

To republish manually, open the workflow in GitHub Actions, choose **Run workflow**, and select `main`.

The repository originated from a Gist-based JSON Resume publishing template. The résumé content and repository metadata have been personalized for Ashkbiz Danehkar.

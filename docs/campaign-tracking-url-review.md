# Campaign Tracking URL Review

Use this guide to verify the destination URL that will be published in an ad, email, or partner placement. The check covers the URL entered at publication, the address visitors actually reach, and the values your measurement tool records.

## 1. Define the expected tracking values

Agree with the reporting owner on approved values for source, medium, and campaign before creating links. Keep capitalization and naming consistent across related placements. If you use additional fields for creative variations, document them alongside the core values. Use campaign names or internal identifiers that can safely appear in a URL rather than personal data.

## 2. Test the actual published path

1. Copy the exact URL from the campaign draft. Check that it points to the intended page and contains the required parameters.
2. If the destination already has a query string, confirm the new fields are joined correctly. Check that each required parameter appears once and that special characters are encoded.
3. Open the URL in a fresh browser session on mobile. Compare the final destination with the expected page and check whether redirects preserved the required parameters.
4. Record a labelled test visit. In the appropriate measurement view, compare the recorded source, medium, and campaign with the expected ones.
5. Save the tested URL and verification date beside the placement. Retest after changing the destination, redirect, or tracking template.

## Example verification record

| Placement | Expected source | Expected medium | Evidence |
| --- | --- | --- | --- |
| Newsletter banner | `newsletter` | `email` | Final URL and matching test visit. |
| Paid social creative | `paid_social_platform` | `paid_social` | One set of expected parameters reaches the destination. |
| Short link in a partner placement | `partner_newsletter` | `email` | Both the short link and final URL are recorded. |

If the URL is correct but reporting differs, record both observations. Check the measurement setup and any intermediate redirect separately before changing the approved campaign labels.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit winzirapkdownload.com](https://winzirapkdownload.com/)
<!-- github-publisher:resources:end -->

# Conversion Event QA

Verify measurement with a labelled test journey before using conversion data to evaluate a campaign. Start by defining the event, the user action that should trigger it, and where it should appear. Keep personal information out of the test payload and evidence you share.

## Design the test cases

1. Write the success condition in plain language. For a lead, specify whether it means a button click, a validated form submission, or a record received by the business.
2. List required event fields and the approved values expected for the test. Confirm how the team can distinguish test activity from live traffic.
3. Test a successful journey from the actual landing page. Record the action time, expected event name, and the observed result in the measurement view.
4. Exercise an invalid submission and a repeated button press or page reload. Compare the event count with the intended handling of retries.
5. Check that a separate reporting view receives the expected event if the campaign relies on that downstream view.

## Example test record

| Test journey | Expected event result | Evidence |
| --- | --- | --- |
| Submit a valid labelled enquiry | The intended conversion appears once. | Event name, test time, and observed count. |
| Leave a required field blank | A successful conversion is not counted. | Visible form error and measurement result. |
| Reload the confirmation screen | Count matches the team's retry policy. | Observed events and the reload time. |

Log any difference between user-facing success and the event observed. After a correction, rerun both the valid and invalid paths and record the version of the page that passed.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit adpixel.org](https://adpixel.org/)
<!-- github-publisher:resources:end -->

# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

`get_score` sends one return as `dataframe_split`: `columns` holds the twelve field names below, in this order, and `data` holds one row of values in the same order. All twelve are required (`"required": true` in `given/signature.json`), and each is a number (double):

1. `filing_status` (required)
2. `wages_amt` (required)
3. `taxable_interest_amt` (required)
4. `other_income_amt` (required)
5. `total_income` (required)
6. `agi_amt` (required)
7. `deduction_amt` (required)
8. `deduction_missing` (required)
9. `total_tax_amt` (required)
10. `withholding_amt` (required)
11. `tax_to_agi` (required)
12. `deduction_to_agi` (required)

The call is a POST to the endpoint's invocations address, with an `Authorization: Bearer` header carrying the token read from the secret, and a timeout of `TIMEOUT_SECONDS` (30 seconds).

## Back on success

Status code 200. The score is the first value of the response's `predictions` list (`r.json()["predictions"][0]`): `"yes"` or `"no"`, a relative risk indicator for training, never a finding about a taxpayer. `get_score` returns that value.

## Back on failure

`get_score` returns `"no score now"` (the constant `NO_SCORE`) in each of these three failures, and prints which one happened, so the case page never hangs or shows an error for them:

* Refused: status 401 or 403 (a wrong or missing token). Returns `"no score now"`.
* Bad request: status 400 (for example, a required field left out); any other status that isn't 200 is handled the same way. Returns `"no score now"`.
* No answer in time: no status code, because no response arrives within 30 seconds and `requests` raises a timeout. Returns `"no score now"`.

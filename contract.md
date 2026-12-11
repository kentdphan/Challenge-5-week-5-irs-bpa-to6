# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

Twelve fields go in, in this order, and every one of them is required (given/signature.json marks each `"required": true`): filing_status, wages_amt, taxable_interest_amt, other_income_amt, total_income, agi_amt, deduction_amt, deduction_missing, total_tax_amt, withholding_amt, tax_to_agi, deduction_to_agi. get_score sends them as one row, in this order, under `dataframe_split`.

## Back on success

On success the endpoint answers with status code 200, and the score is the first value under `predictions` in the response body: get_score returns `r.json()["predictions"][0]`. The endpoint answers "yes" or "no", and that is the score.

## Back on failure

When the call is refused (status 401 or 403), when it gets a bad request (status 400, or another 4xx), or when no answer comes in time (the 30-second timeout runs out), get_score returns "no score now" instead of a score.

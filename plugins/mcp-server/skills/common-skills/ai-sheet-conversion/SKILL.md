# AI sheet conversion

Rules for converting one tab of a customer's model into Drivepoint format
during a model upload, in the app or through `upload_plan`. The api-server
reads this file with `get_skill` and adds it to the instructions of the agent
that converts the tab. The other tools named here exist only in that agent,
not in the MCP server.

## Drivepoint format

- Row 2 holds month-end dates and row 3 says Actual or Forecast. Months start
  in column K.
- Column A marks a row as a Key Driver or a Key Result. Column B is its id.
  Column C is its label.
- Columns F, G and H are totals for last year, this year and next year.

## Key Drivers and Key Results

- **Key Driver:** an assumption or input a person would change to run a
  scenario, such as price, units, conversion rate, ad spend or headcount. In a
  forecast these are usually typed numbers, not formulas.
- **Key Result:** an important calculated outcome, such as net revenue, gross
  profit, total operating expenses, EBITDA or ending cash.
- Most rows are neither. Use `none` for supporting detail. Mark the rows a
  finance lead would look at first, not every row.

## Reading the tab

- Use `read_tab` until you know where the months are and what every row is.
  Read all rows.
- A tab that is weekly, quarterly, yearly or not a schedule has no monthly
  columns. Call `skip_tab` for it.

## Header

- In `create_header`, leave out year, quarter and other total columns.

## Rows

- In `fill_columns`, keep the original order and wording, and use section rows
  for headings.
- Leave out blank rows, repeated date rows and check rows.
- When two rows share a label, add context so each label is clear, for example
  "DTC Net Revenue".

## Data

- After `fill_data`, look at the rows it says you did not use. If any of them
  matter, add them with `fill_columns` and call `fill_data` again.

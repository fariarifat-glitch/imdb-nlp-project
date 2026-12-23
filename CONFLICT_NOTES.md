# Merge Conflict Notes

## What caused it
The Status line in README.md was edited differently on two branches.
- proposal: "Status: Proposal complete, ready for review"
- main: "Status: Waiting for proposal approval"

## How I resolved it
GitHub showed a conflict on the Pull Request. I opened "Resolve conflicts", removed the conflict markers, and combined both lines into:

"Status: Proposal complete, waiting for approval"

Then I clicked "Mark as resolved" and "Commit merge".

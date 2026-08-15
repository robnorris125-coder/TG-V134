# TennisGrowth V134 Architectural Clean-Up

V134 is a consolidation build, not a feature expansion.

## Architecture
The recent stacked V126-V133 patch scripts are removed. The current product rules are controlled by one V134 controller layered over the older core application.

## Role Context
Role-dependent working areas show the active role.

## Qualitative Input
The existing speech engine is retained, but the visible states are simplified to:
Speak -> Stop listening -> Speak

No Speak again.
No Use microphone.

Qualitative forms use clear question spacing and a single helper line.

## Qualitative Advice
Solve a Problem, Find Opportunities and Review My Business end in:
Review my information -> Request Expert Review -> Expert Review requested.

No automated qualitative business recommendation is allowed.

## My Business
Role-specific photography is used.
A single editor is used for business context.
Saving shows Information updated and the saved information.

## Growth Intelligence
Growth Intelligence has a dedicated numeric component:
visible number field + Speak.

No Type button is required for numeric fields because the number field itself is directly editable.
Qualitative form code does not modify Growth Intelligence fields.

Growth Intelligence remains factual:
calculations, comparisons, movement and reporting history.
Business action advice remains Expert Review.

## Notifications
The bell is Home-only with an explicit close control.

## Commercial boundary
Growth Intelligence explains what the data shows.
Expert Review decides what to do.

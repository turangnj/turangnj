# University Inventory

This prototype tracks equipment across buildings, floors and rooms. It supports inventory assignments, transfer requests, verification during audits and printable QR labels.

## Implementation

Physical location and transfer state are represented separately. A transfer can therefore move through an approval workflow while inventory views still show the current location. Role-specific views support different operational tasks, and a PDF export path supports printable records.

The unit of work in the application is a single item. Its inventory record can be located by building and room, identified through a QR label and checked during an audit. This connects the interface staff use on a floor with the records reviewed by the administrator.

This portfolio entry describes the workflow with no real inventory records or generated documents.

**Stack** · PHP, MySQL, Dompdf, Endroid QR Code

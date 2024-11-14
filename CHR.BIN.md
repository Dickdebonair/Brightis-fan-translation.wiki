#### Determining the Table - CHR.BIN

We believe it could be:

- Following the same pattern as `OVR.BIN` as it:
  - follows the mentioned pattern
  - Count checks out
  - table pattern visibly stops after selected area
  - columns only contain increasing values in an unbroken pattern
- The offset should only be shifted by 2, the size also shifted by 2.
- This one may not be the table for the whole BIN file, but maybe just one blob of many.
- Shifting the offset here doesn't make much sense beyond 2, and never coincides with clear `00` patches.

![CHR BIN table](https://github.com/user-attachments/assets/7febfb9f-197e-49a0-b4f9-0b27d87fdfee)
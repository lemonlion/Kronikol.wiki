# Large Response and Diagram Handling

The library automatically handles large content:

- **Response bodies over 15 KB** are split across multiple diagram segments with "Continued From Previous Diagram" / "Continued On Next Diagram" markers.
- **Encoded PlantUML exceeding 2,000 characters** triggers an automatic diagram split. The new diagram continues with the same participants and auto-numbered steps.
- **Long URLs exceeding 100 characters** are wrapped across multiple lines in the diagram.

This ensures diagrams remain renderable by the PlantUML server (which has URL length limits) while preserving all captured information.

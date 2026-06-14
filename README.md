Power Storage Product Inspection System using Cognex In-Sight 7200
Project Overview

This project implements an automated machine vision inspection system for a power storage product (Power Bank) using a Cognex In-Sight 7200 Vision Sensor. The system verifies critical product features including pin presence, cord alignment, light indicator functionality, QR code readability, and product fixture location to ensure quality and consistency during manufacturing.

Hardware Setup
Camera
Cognex In-Sight 7200 Vision Sensor
Lighting
Red LED Light
Lens
Fujinon 12.5 mm Lens
Red Light Filter
Inspection Parameters

Working Distance: 581 mm
Exposure: 28 ms
Aperture: f/1.7

Inspection Tools
#	Tool Name                     Cognex Tool
1	Name_QR	                      Read 2D Code
2	Brick_Fixture	                PatMax Pattern
3	Pins_Presence	                Brightness
4	Cord_Alignment	              Edge Pairs
5	Light_Indicator	              Blobs

Inspection Process
1. Pins Presence Inspection

Objective
Verify the presence and correct placement of all three charging port pins.

Tool Used
Brightness Tool
Fixture: Brick_Fixture.Fixture

Methodology
The Brightness tool is used to create contrast between the charging port slots and the metal pins. Due to slight positional variations of the pins, the fixture is applied first to maintain inspection accuracy.

Acceptance Range
Brightness Value:
Minimum: 99.593
Maximum: 131.724

Result
PASS: All three pins detected within acceptable brightness range.
FAIL: One or more pins missing or improperly positioned.
2. Cord Alignment Inspection
Objective

Verify proper placement and alignment of the charging cord.

Tool Used
Edge Pairs Tool
Fixture: Brick_Fixture.Fixture
Methodology

The Edge Pairs tool detects the edges of the cord and evaluates its position. Since cable shape changes when improperly aligned, edge detection provides reliable inspection results.

Edge Transition Settings

First Edge:

Light → Dark

Second Edge:

Dark → Light
Result
PASS: Cord positioned correctly.
FAIL: Cord misaligned or incorrectly placed.
3. Light Indicator Inspection
Objective

Verify the functionality of battery-level indicator LEDs.

Tool Used
Blob Counting
Methodology

The system counts illuminated LED indicators on the power bank. The inspection passes only when all required LEDs are detected.

Configuration
Blob Color: White
Minimum Area: 7.0 Pixels
Result
PASS: All required LED indicators detected.
FAIL: Missing or non-functional indicator LEDs.
4. QR Code Inspection
Objective

Read and validate the QR code printed on the product.

Tool Used
Read 2D Code
Methodology

A QR code containing identification information is inspected using Cognex's 2D code reading tool. Proper lighting and contrast are essential for accurate decoding.

Result
PASS: QR code successfully decoded.
FAIL: QR code unreadable, damaged, or missing.
5. Product Fixture (Brick_Fixture)
Objective

Establish a stable reference coordinate system for all inspections.

Tool Used
PatMax Pattern Matching
Fixture Name

Brick_Fixture

Methodology

The fixture is created using the text "BRICK" enclosed within a rectangular region. PatMax locates the reference pattern and generates a fixture coordinate system used by all subsequent inspection tools.

Benefits
Compensates for product movement.
Improves repeatability.
Ensures accurate measurements regardless of part position.
Inspection Workflow
Locate product using PatMax Fixture (Brick_Fixture).
Read QR code using Read 2D Code tool.
Verify charging pin presence using Brightness tool.
Check cord alignment using Edge Pairs tool.
Count LED indicators using Blob tool.
Generate PASS/FAIL result.
Expected Output

The vision system provides:

Product Identification (QR Code Data)
Pin Presence Status
Cord Alignment Status
LED Indicator Status
Overall PASS/FAIL Decision
Software Platform
Cognex In-Sight Explorer
In-Sight Spreadsheet Environment
PatMax Pattern Recognition
Edge Detection Algorithms
Blob Analysis
2D Code Reader
Applications
Power Bank Manufacturing
Battery Pack Assembly Inspection
Consumer Electronics Quality Control
Automated Production Line Inspection
Author

Dhruv's Vision Inspection Project

Developed using Cognex In-Sight 7200 Machine Vision System.

# 3. Problem Definition

## Need Statement

Modern hobbyists, educators, and students often seek affordable, simple, and customizable solutions to draw images, diagrams, or text on small media (e.g., stickers, note cards, or miniature paper sheets). Existing printers or plotters are often expensive, complex, or lack the DIY appeal. A low-cost, small-scale mini printer (pen-based plotter) that can be built from readily available materials and components—such as plywood, inexpensive servo motors, and an Arduino—would address this gap. This device should reliably reproduce basic vector graphics, text, and simple pixel art on small surfaces, empowering learners and makers to understand the fundamentals of CNC motion control and basic electronics.

## 3.1 Question and Answer

**Q:** Why create a mini pen-based printer rather than using a conventional printer?  
**A:** A mini pen plotter is simpler, lower-cost, and more educational. It allows users to understand mechanical systems, Arduino programming, and basic CAD-to-motion workflows.

**Q:** What size of media will it handle?  
**A:** The printer targets small, sticker-sized surfaces. Typical dimensions might be in the range of 50–80 mm in width and length.

**Q:** How precise does it need to be?  
**A:** The printer should offer sufficient accuracy to produce legible text (3–5 mm character height) and simple drawings. High-end CNC accuracy is not required, but reasonable repeatability and neat line quality are desirable.

**Q:** What resources are available for construction?  
**A:** Basic hand tools or a laser cutter for the frame, Arduino as the controller, SG90 servos for motion, and commonly available glue and springs.

## 3.2 Basic Survey and Requirements

A brief informal survey of hobbyists and students reveals the following needs and requirements:

- **User Skill Level:** Should be suitable for beginners who have basic Arduino knowledge.
- **Affordability:** Utilize readily available, inexpensive components (servos, plywood, simple fasteners).
- **Ease of Assembly:** Components should be easy to fit together, requiring minimal specialized tools.
- **Basic Customizability:** Users should be able to experiment with different pens or slightly larger paper sizes.
- **Open Documentation:** Clear instructions, code examples, and troubleshooting steps should be provided.

From these findings, the core requirements include low cost, simple construction, basic drawing functionality, and a straightforward learning curve.

## 3.3 Identifying Client's Objectives

The hypothetical “client” (which could be an educator, maker community, or hobbyist) seeks an approachable introduction to mechanical and electronics integration. The objectives include:

- Provide an educational platform to learn about electromechanical systems.
- Enable users to quickly see results of their efforts (i.e., produce a recognizable drawing).
- Offer a pathway to expand or modify the project (e.g., using different inks, slightly larger frames).

**Problem Definition Version 1.1**  
**Initial Draft:**  
"Build a small, affordable pen-based mini printer powered by Arduino and servos that can draw simple images and text onto small pieces of paper. The device should be easy to assemble, operate, and modify, targeting beginners and hobbyists looking to understand basic mechanical and electronic principles."

## 3.4 Identify Constraints

Several constraints shape the solution:

- **Budgetary:** Use low-cost components (e.g., < $50 in materials).
- **Material Availability:** Parts should be obtainable from common hardware stores or online hobby shops.
- **Precision Limitations:** With hobby-grade servos, fine-line precision is limited. The design must account for some mechanical play.
- **Size Constraints:** The device’s footprint should be small enough to fit on a desk and handle only small media.
- **Time Constraint:** The project should be completable within a few weeks for a beginner, involving less complex calibration steps.

**Problem Definition Version 1.2**  
**Refined Draft (Incorporating Constraints):**  
"Develop a low-cost mini pen plotter using Arduino and SG90 servos that draws simple line art and text onto small media. The device must be constructed from readily available materials (plywood, simple fasteners, and basic electronics), be completed by a novice within a short timeframe, and accept minor variations in dimensions and components without complex recalibration."

## 3.5 Establish Functions

To meet the objectives and constraints, the device must perform several key functions:

- **Linear Motion on Two Axes:** Move a pen along an X-axis carriage and a Y-axis sliding platform to position the pen accurately over the paper.
- **Pen Up/Down Movement (Z-action):** Lift and lower the pen to start and stop drawing without repositioning.
- **Controlled Movement via Microcontroller:** Translate digital instructions (e.g., from Arduino sketches or simple G-code-like commands) into physical motions.
- **Modular and Adjustable Pen Holder:** Allow different pens or markers and adjust the pen height or pressure easily.
- **Feedback-Free Operation:** Achieve acceptable accuracy without complex sensors or feedback loops, relying on careful calibration and mechanical simplicity.

**Problem Definition Version 1.3**  
**Further Refined Draft (After Establishing Functions):**  
"Create a beginner-friendly, low-cost Arduino-based mini pen plotter that can move a pen over a small drawing area to reproduce simple images and text. The machine uses SG90 servos for two-axis motion and pen lift, operates without advanced sensors, and allows easy pen swapping. It should be simple enough to assemble with basic tools, stable enough to produce legible drawings, and flexible enough to accommodate minor modifications by the user."

---

By iterating the problem definition through these stages—incorporating the need statement, user Q&A, survey insights, client objectives, constraints, and functional requirements—we arrive at a comprehensive, actionable project definition that guides all subsequent design and implementation steps.

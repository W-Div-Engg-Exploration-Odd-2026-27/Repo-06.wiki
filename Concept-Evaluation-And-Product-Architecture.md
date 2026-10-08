PUGH CHART

<table>
  <tr>
    <th>Criteria</th>
    <th>Design 1<br>Colour + Servo</th>
    <th>Design 2<br>Sieve</th>
    <th>Design 3<br>Conveyor + Colour</th>
    <th>Design 4<br>Mechanical Gate</th>
  </tr>

  <tr>
    <td>Cost</td>
    <td>0</td>
    <td>+</td>
    <td>-</td>
    <td>+</td>
  </tr>

  <tr>
    <td>Sorting Accuracy</td>
    <td>0</td>
    <td>-</td>
    <td>+</td>
    <td>-</td>
  </tr>

  <tr>
    <td>Simplicity</td>
    <td>0</td>
    <td>+</td>
    <td>-</td>
    <td>+</td>
  </tr>

  <tr>
    <td>Processing Speed</td>
    <td>0</td>
    <td>-</td>
    <td>+</td>
    <td>0</td>
  </tr>

  <tr>
    <td>Ease of Construction</td>
    <td>0</td>
    <td>+</td>
    <td>-</td>
    <td>+</td>
  </tr>

  <tr>
    <td>Automation</td>
    <td>0</td>
    <td>-</td>
    <td>+</td>
    <td>-</td>
  </tr>

  <tr>
    <td>Maintenance</td>
    <td>0</td>
    <td>+</td>
    <td>-</td>
    <td>+</td>
  </tr>

  <tr>
    <th>Positive (+)</th>
    <th>0</th>
    <th>4</th>
    <th>2</th>
    <th>4</th>
  </tr>

  <tr>
    <th>Negative (-)</th>
    <th>0</th>
    <th>2</th>
    <th>4</th>
    <th>2</th>
  </tr>
</table>



| Point Number | Title / Phase | Grain Sorter Project Deliverable & Information Summary |
| :--- | :--- | :--- |
| **5.** | **Concept Evaluation & Product Architecture** | **Pugh Chart Analysis:** Comparing alternative design concepts (Designs 1–4) against an established baseline criteria framework (Safety, Cost, Portability, Parts Standardization, and Operational Simplicity). |
| **5.1** | Justifications for Score Given | Comprehensive operational trade-offs for each layout, scoring Design 4 highest due to its balanced combination of custom safety shrouds, standard off-the-shelf electronics, and modular frame optimization. |
| **5.2** | Selected Design | **Design 4 officially designated** as the final deployment architecture, meeting structural footprint metrics, keeping overall unit costs below $150, and optimizing sorting accuracy. |
| **5.3** | Product Architecture | **System Layout Breakdown:** Defining the physical arrangement mapping, including structural layout of the automated hopper intake channel, sensor platform housing, electrical control core box, and automated diversion bins. |
| **5.4** | Function Clustering | **Functional Group Integration:** Combining independent sub-tasks into physical clusters: (1) *Feeding Unit* (vibratory channel and gravity gate), (2) *Sensing and Core Logic* (optical sensor suite + microcontroller shield), and (3) *Ejection Mechanics* (servo-activated flip gate). |
| **5.5** | Interaction Between Subsystems | **Interface Flow Mapping:** Specifying electrical connectivity constraints (microcontroller driving the separation servo) and material flow behavior (grains cascading down the physical chute from detection points into sorted classification bins). |



| Client Objectives (Criteria) | Design 1 (Baseline) | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: |
| **High Sorting Accuracy** | **DATUM** | + | + | + |
| **Operational Safety** | **DATUM** | + | + | + |
| **Low Cost / Affordability** | **DATUM** | - | - | - |
| **Portability & Compactness** | **DATUM** | - | - | S |
| **Use of Standard Parts** | **DATUM** | - | - | S |
| **Ease of Operation** | **DATUM** | - | + | + |
| **Total Plus (+)** | 0 | 2 | 3 | 4 |
| **Total Minus (-)** | 0 | 4 | 3 | 1 |
| **Total Same (S)** | 5 | 0 | 0 | 2 |
| **Net Score** | **0** | **-2** | **0** | **+3** |
| **Rank** | **3** | **4** | **2** | **1** |
| **Decision** | **Reject** | **Reject** | **Modify** | **Develop** |

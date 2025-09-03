#  Heat Transfer Simulation of a Fin-Plate Heat Exchanger

This MATLAB project provides a detailed numerical simulation of the steady-state temperature distribution in a fin-plate heat exchanger system. It employs the **Finite Difference Method (FDM)** to solve the 2D heat equation across two plates and the 1D heat equation along four connecting fins.

The analysis is comprehensive, including initial temperature profiling, extensive visualization, sensitivity analysis of heat generation, and an optimization routine to determine the ideal fin length for minimizing heat loss.



---

##  Core Physics & Methodology

The script models a steady-state thermal environment where heat is transferred through three primary mechanisms:

-   **Conduction:** Heat moving through the solid materials of the plates and fins, governed by their thermal conductivity ($k$).
-   **Convection:** Heat transfer from the surfaces of the plates and fins to the surrounding air, governed by the convection coefficient ($h$).
-   **Internal Heat Generation:** A uniform heat source ($q$) located within the first plate.

The simulation uses an **iterative relaxation solver** to repeatedly calculate the temperature of each node in a grid until the values converge, representing the final, stable temperature distribution.

---

##  Features

This script is a multi-stage analysis tool with four key capabilities:

1.  **2D/1D Temperature Simulation:**
    -   Calculates the 2D temperature field for two plates with distinct boundary conditions and geometries. Plate 2 is mathematically rotated by 45 degrees to simplify the grid calculations.
    -   Computes the 1D temperature profile along four fins, using the calculated plate temperatures as boundary conditions.

2.  **Rich Data Visualization:**
    -   Automatically generates a figure with **12 subplots** to provide a complete visual summary of the thermal analysis.
    -   Visualizations include 3D surface plots, 2D heatmaps, contour plots for the plates, and 1D line graphs for the temperature gradient along each fin.

3.  **Interactive Sensitivity Analysis:**
    -   Prompts the user to enter a new value for the internal heat generation rate ($q$).
    -   Re-runs the entire simulation to demonstrate how the system's temperatures and total heat loss respond to changes in the heat source.
    -   Performs an energy balance check (`q_generated / Q_lost`) to validate the simulation's accuracy.

4.  **Fin Length Optimization:**
    -   An advanced routine that iterates through a range of fin lengths (10-100 cm) to find the optimal length that **minimizes convective heat loss**.
    -   This feature uniquely uses a **length-dependent convection coefficient** (`h_new`), modeling a realistic scenario where fluid dynamics and heat transfer efficiency change with the fin's geometry.

---

## How to Use

1.  **Prerequisites:** You need to have MATLAB installed on your system.
2.  **Download:** Clone this repository or download the `.m` file.
3.  **Run the Script:** Open the script in MATLAB and click the **Run** button or type the script's name in the command window and press Enter.
4.  **User Input:** The script will pause during the "Sensitivity Analysis" section and prompt you in the command window to provide a new heat generation value.
    ```matlab
    Enter the new value of generated heat in W:
    ```
    Enter a number and press **Enter** to continue the simulation.
5.  **Analyze Results:** The script will output a figure with all the plots and print the results from the sensitivity and optimization analyses to the MATLAB command window.

---

## 📊 Expected Output

After running, the script will produce:

1.  **A Figure Window:** A single window containing a 4x3 grid of plots visualizing the temperature distributions.
2.  **Command Window Output:** Text displaying key calculated values, similar to this:

    ```
    The value of q/Q0_tot is:
        0.9985

    The value of q_new/Q1_tot is:
        0.9991

    The minimum value of wasted heat for all fins is (W):
       -52.7310

    And the length of that minimum is (cm):
        88

    Elapsed time is 21.4591 seconds.
    ```

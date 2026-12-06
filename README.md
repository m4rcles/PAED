APDS Final Project — Non-Linear Data Structures

La Salle – Universitat Ramon Llull · 2026–2027

Marc Vallvé Palerm, Ignasi Rebordosa Cots, and Marc Salvatella Ferrerfàbrega

The project is a Python notebook with three parts. Section 2.1 analyses a directed supply-chain graph. Section 2.2 searches and updates a binary search tree of inhabitants. Section 2.3 manages an inventory using a hash table.


Requirements:

Use Python 3.14.5 for the setup below. Open the notebook in Visual Studio Code with the Python and Jupyter extensions. The local setup uses VS Code 1.148.0, Python extension 2026.10.0, and Jupyter extension 2025.9.1.


Package, version and use:
ipykernel 7.4.0 Running the notebook in VS Code 
networkx 3.7 Topological ordering, Dijkstra's algorithm, and PageRank 
scipy 1.18.1 NetworkX's PageRank calculation 
matplotlib 3.11.2 The inventory colour chart


Setup and execution:

1. Extract the project and open the folder containing `paed_code.ipynb` and `Datasets/` in VS Code. Run the setup commands from that folder.

   Windows (PowerShell)

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install ipykernel==7.4.0 networkx==3.7 scipy==1.18.1 matplotlib==3.11.2
  
2. Open `paed_code.ipynb`. Click Select Kernel and choose the Python interpreter in `.venv`.
3. Use Run All or run the cells in order from top to bottom. When a cell asks for input, enter the value in the input box and press Enter. The notebook waits for your response before continuing.
4. In the final inventory menu, enter `5` to display the broken-invention colour statistics and `0` to exit. Tree and inventory edits are held in memory. Restart the kernel and rerun the notebook to reload the original data.


Datasets and sample inputs:

| Section | Default dataset | Example inputs in prompt order |
| --- | --- | --- |
| 2.1 Graphs | `Datasets/Graphs/aCityXS.paed` | Enter `78` for Commercial Intelligence, then `78` and `103` for Raw Material Transport. The fastest route is `[78, 8, 103]` and takes 42 minutes. |
| 2.2 Binary search trees | `Datasets/Trees/treeS.paed` | Enter `D` and `675` to delete an inhabitant. Enter `36.3149` and `profiterole` for Spy Search, `36` and `37` for Clone Capture, and `2718` and `267` for Infection Origin. The lowest common ancestor has ID `2718`. |
| 2.3 Hash tables | `Datasets/Tables/tablesXXL.paed` | Enter `3`, then `UltraContraptionware Innovative Mechanism I` to find a functioning red invention. Enter `5` to display the chart and `0` to exit. |

To try a different dataset, change the relevant path in the notebook's loading cell and rerun that section from the loader onward. Keep the `Datasets/` folder beside the notebook so its relative paths resolve.

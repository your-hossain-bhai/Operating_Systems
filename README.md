# Operating Systems Memory Allocation Simulator

An interactive browser-based simulator for classic operating system memory allocation strategies. It lets you compare how processes are placed into memory partitions using First Fit, Best Fit, Worst Fit, and Next Fit.

## Features

- Simulates First Fit, Best Fit, Worst Fit, and Next Fit allocation algorithms.
- Visualizes memory partitions and allocated processes in real time.
- Supports drag-and-drop reordering of processes and partitions.
- Lets you add and remove processes and partitions dynamically.
- Shows detailed allocation logs during each simulation run.

## How To Run

This project is a static web app, so you only need a browser.

1. Open `index.html` in your browser.
2. Add processes or memory partitions if you want to customize the scenario.
3. Select an allocation algorithm.
4. Click **Start** to run the simulation.
5. Use **Reset** to clear allocations and run again.

## Project Structure

- `index.html` - App layout and UI shell.
- `style.css` - Custom styling for scrollbars, drag states, and animations.
- `script.js` - Simulation logic, rendering, drag-and-drop, and logging.

## Notes

- The app loads Tailwind CSS and Lucide icons from a CDN.
- The default scenario includes sample processes and partitions so you can see the simulator working immediately.

## License

No license has been specified for this repository yet.
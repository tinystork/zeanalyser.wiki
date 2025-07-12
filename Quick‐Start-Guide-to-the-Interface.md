Quick-Start Guide to the Interface
The file analyse_gui.py implements a graphical interface for astronomical image analysis.
Button labels in French are defined in zone.py.
Below is the function of each button (except Analyze & Stack).

1. General Configuration Area
Browse
Selects the input folder or the log file, depending on the field.

Organize Files
Runs the organize_files procedure, which applies all pending actions (move, delete, etc.) on the analyzed files.

Send Reference
Sends the computed reference image to the main program via send_reference_to_main.

2. SNR Analysis
Apply SNR Reject
Applies the SNR rejects defined by the slider or current selection, using apply_pending_snr_actions_gui.

3. Trail Detection & Parameters
Numeric fields (Sigma, Canny thresholds, etc.) include tooltips to assist data entry.

The checkbox toggles trail detection on or off.

4. Actions on Rejected Images
Three radio options:

Move to Rejection Folder

Permanently Delete

Do Nothing (keep all)

5. Main Buttons
Analyze Images
Starts the analysis in a dedicated thread (start_analysis).

View Results
Opens a detailed visualization window via visualize_results.

Open Log File
Opens the log file in the system’s default application.

Manage Markers
Opens a window to remove .astro_analyzer_run_complete markers in analyzed folders.

Apply Recommendations
Applies the list of recommended images and marks others for deletion or moving via _apply_recommendations_gui.

Back / Quit
Closes the interface or returns control to the calling application (return_or_quit).

6. Visualization Window
When you click View Results, a new window offers:

Export Recommended List (.txt)
Saves the list of recommended images to a text file via export_recommended_list.

Export All Kept
Exports all retained images.

Apply Starcount Reject

Filter FWHM

Filter Eccentricity

Apply SNR Reject
These four buttons apply their respective filters or rejects defined by the sliders in the visualization window.

Apply Recommendations
Same function as in the main window, accessible here.

Close
Closes the visualization window and frees associated resources.

By using these controls, you can:

Configure your image analysis settings.

Run the SNR study or trail detection.

Apply filters to the results.

Manage exporting or deleting low-quality files.
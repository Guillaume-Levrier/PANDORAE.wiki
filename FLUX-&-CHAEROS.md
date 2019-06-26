## Users

Flux is the user interface used to retrieve & load data into PANDORÆ. When you enter Flux (either from the menu or by hitting the "2" key shortcut), Cascade is displayed. Cascade is a visual representation of data flows in PANDORÆ. Its different tabs are explicited in the relevant manual sections. Clicking one of Cascade's tabs will diplay this tab's content and actions. Clicking the left arrow on the top right of the Flux window will bring you back to Cascade. 

Tabs require your input. All inputs have **validation buttons**. If you don't _click_ the validation button linked to the input, your input won't be taken into account. 

If you're performing a data retrieval, upload or modification task, you're expected to **reload Flux** by pressing the reload button on the top right of the Flux window.

## Developers

Flux is a window whose thread is used for _light purposes_ only, such as displaying the datasets available in the local database, or sending a simple request to an external API. All heavy-duty requests are performed through a new window created for that purpose: Chaeros. 

Chaeros is an invisible window whose thread is dedicated to performing heavier tasks. Thus, it won't freeze your other (visible windows). You can have several Chaeros windows opened at the same time. 

Chaeros sends messages back to the main window, whose main field will display either updates on the process, error notifications, or final results. However, if you do have several chaeros processes running simultaneously, checking the console logs will is necessary to know which notification belongs to which process.
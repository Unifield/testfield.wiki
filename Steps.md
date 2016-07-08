

### First steps

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I log on the homepage<br><br>**Example**: I go on the homepage | <img src="https://github.com/hectord/testfield/blob/master/media/image1.png" width="400"/> |
| I log into _"INSTANCE_NAME"_ as _"USERNAME"_ with password _"PASSWORD"_<br><br>**Example**: I log into "HQ1" as "supply-manager" with password "1234" | <img src="https://github.com/hectord/testfield/blob/master/media/image2.png" width="400"/> |
| I log into _"INSTANCE_NAME"_<br><br>**Example**: I log into _"HQ1"_ | <img src="https://github.com/hectord/testfield/blob/master/media/image3.png" width="400"/> |
| I log out<br>**Example**: I log out | <img src="https://github.com/hectord/testfield/blob/master/media/image4.png" width="400"/> |

### Synchronization

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I synchronize "INSTANCE NAME"<br><br>**Example**: I synchronize _"HQ1"_<br><br>**:information_source:** : You don’t need to be logged in when you synchronize. It will work anyway. | - |

### Go to the right interface

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I open tab menu _"TAB MENU NAME"_<br><br>**Example**: I open tab menu _"PURCHASES"_ | <img src="https://github.com/hectord/testfield/blob/master/media/image5.png" width="400"/> |
| I open accordion menu _"ACCORDION NAME"_<br><br>**Example**: I open accordion menu _"Claim"_<br><br><br>**:warning:** : Don’t try to open an accordion that is already open | <img src="https://github.com/hectord/testfield/blob/master/media/image6.png" width="400"/> |
| I open tab _"TAB NAME"_<br><br>**Example**: I open tab _"Nomenclature"_ | <img src="https://github.com/hectord/testfield/blob/master/media/image7.png" width="400"/> |
| I click on menu _"MENU NAME"_ and open the window. <br>**Example**: I click on menu _"Purchase Order Follow-Up"_ and open the window<br>**:warning:** : You must use this step when a window opens after clicking on the menu (as show here). Otherwise, your next step will be blocked.<br><br>If you need to open submenus, separate the menu’s names by a "\|"<br>**Example**: I click on menu _"Theoretical Kit\|Theoretical Kit Item"_ and open the window | <img src="https://github.com/hectord/testfield/blob/master/media/image8.png" width="400"/> <img src="https://github.com/hectord/testfield/blob/master/media/image9.png" width="400"/> |
| I click on menu _"MENU NAME"_<br><br>**Example**: I click on menu _"Financial Accounting\|Journals\|Journals"_<br><br>If you need to open submenus, separate the menu’s names by a "\|". | <img src="https://github.com/hectord/testfield/blob/master/media/image10.png" width="400"/> |

### Fill fields (outside a tabular format)

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I fill _"FIELD NAME"_ with _"VALUE"_<br>**Example**: I fill “Code” with _“MY_CODE”_<br><br>**:warning:** :  If you want to set a value in a select box you have to use the exact name as used in the interface.<br>**:warning:** : If you want to change the value of a checkbox you have to choose between “yes” and “no”. | <img src="https://github.com/hectord/testfield/blob/master/media/image11.png" width="400"/> |
| I fill _"FIELD NAME"_ with _"VALUE"_ and open the window<br>**Example**: I fill "Supplier" with _"HQ1C1"_ and open the window<br><br>We sometimes want to fill a field with a value that appears in several options (for example: if we want to type 'HQ1' that could be translated to 'HQ1', 'HQ1C1' or 'HQ1C1P1'). As a result, UniField opens a new window to let us choose the right option. This step gives us the possibility to open this new window and select the right option) |  <img src="https://github.com/hectord/testfield/blob/master/media/image35.png" width="400"/> <img src="https://github.com/hectord/testfield/blob/master/media/image36.png" width="400"/>  |
| I fill "FIELD NAME" with table: <br<img src="https://github.com/hectord/testfield/blob/master/media/image37.png" width="400"/><br>**Example**:<br> I fill "File to import:" with table:<br<img src="https://github.com/hectord/testfield/blob/master/media/image37.png" width="400"/><br> **:warning:** : The first line has to be filled with letters in the right order (from left to right, from ‘A’ to ...).<br> **:warning:** : The dates have to use this format YYYY-MM-DD (for example: 2016-05-01).<br> **:warning:** : We don’t handle boolean values yet. This feature will come a bit later. | <img src="https://github.com/hectord/testfield/blob/master/media/image12.png" width="400"/> |

### Click

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I click on _"BUTTON"_<br>**Example**:I click on "New" | <img src="https://github.com/hectord/testfield/blob/master/media/image13.png" width="400"/> |
| I click on _"BUTTON"_ and open the window<br><br>**Example**: I click on "New" and open the window<br><br>**:warning:** : You must use this step when a window opens after clicking on the menu (as show here). Otherwise, your next step will be blocked. | <img src="https://github.com/hectord/testfield/blob/master/media/image14.png" width="400"/> <img src="https://github.com/hectord/testfield/blob/master/media/image15.png" width="400"/> |
| I click on _"BUTTON"_ and close the window<br>**Example**: I click on "Save & Close" and close the window | <img src="https://github.com/hectord/testfield/blob/master/media/image16.png" width="400"/> |
| I click on _"BUTTON"_ until not available<br>**Example**: I click on "Update" until not available<br><br>This step is used when you have to wait on a process to complete. It’s the case in most of the import processes. | - |
| I click on _"BUTTON"_ until _"CONTENT"_ in _"FIELD"_ | - |
| ... if a window is open<br>The step described before that is run only if a window has been opened. Otherwise we just skip it. | - |
| I click on _"BUTTON"_ and close the window if necessary | - |
| I click "BUTTON" until I see:<br>**Example**: I click "Search" until I see:<br><br>When a process is asynchronous we have repeat an action until a new row appears in a table. You can do that with this step. It will wait until we reach the timeout set at runtime. | <img src="https://github.com/hectord/testfield/blob/master/media/image36.png" width="400"/> |
| I click _"BUTTON"_ until I don’t see:<br><br> | - |
| I toggle on _"BUTTON"_<br>**Example**: I toggle on "STOCKABLE" | <img src="https://github.com/hectord/testfield/blob/master/media/image17.png" width="400"/> |
| I toggle off _"BUTTON"_<br>**Example**: I toggle off "STOCKABLE" | <img src="https://github.com/hectord/testfield/blob/master/media/image18.png" width="400"/> |
| I close the window | <img src="https://github.com/hectord/testfield/blob/master/media/image19.png" width="400"/> |
| I click _"BUTTON"_ in the side panel<br>**Example**: I click "Auto POs creation" in the side panel<br><br>**:warning:** : You don’t have to open the side panel before clicking. We will open it automatically. | <img src="https://github.com/hectord/testfield/blob/master/media/image20.png" width="400"/> |
| I click _"BUTTON"_ in the side panel and open the window<br>**Example**: I click "Source lines" in the side panel and open the window<br><br>**:warning:** : You don’t have to open the side panel before clicking. We will open it automatically.<br>**:warning:** : You must use this step when a window opens after clicking on the side menu (as show here). Otherwise, your next step will be blocked. | <img src="https://github.com/hectord/testfield/blob/master/media/image21.png" width="400"/> <img src="https://github.com/hectord/testfield/blob/master/media/image22.png" width="400"/> |

### Checks

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I should see _"CONTENT"_ in _"FIELD"_<br>**Example**: I should see "MSF OCG_HQ" in "Warehouse"<br><br>**:information_source:** : If you don’t want to type the whole text (or you don’t know it), you can use a wild card character: “*”.<br>**Example**: I should see "*OCG*" in “Warehouse” | <img src="https://github.com/hectord/testfield/blob/master/media/image23.png" width="400"/> |
| I should see a text status with _"TEXT"_<br>**Example**: I should see a text status with "Purchase order '*' is validated."<br><br>**:information_source:** : If you don't want to type the whole text (or you don’t know it), you can use a wild card character: "*". | <img src="https://github.com/hectord/testfield/blob/master/media/image24.png" width="400"/> |
| I should see in the main table the following data:<br><br>**Example**: I should see in the main table the following data: | <img src="https://github.com/hectord/testfield/blob/master/media/image25.png" width="400"/> |
| I should see a popup with "TEXT"<br>**Example**: I should see a popup with "Analytic allocation is mandatory for this line: *".<br><br>**:warning:** : If you don’t want to type the whole text, you can use a wild card character: "*". | <img src="https://github.com/hectord/testfield/blob/master/media/image26.png" width="400"/> |

### Tables

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I fill _"CONTENT"_ within column _"COLUMN"_<br>**Example**: I fill "MZ190-SUPZZZ" within column "COST CENTER" | <img src="https://github.com/hectord/testfield/blob/master/media/image27.png" width="400"/> |
| I fill "CONTENT" within column "COLUMN " and open the window<br>**Example**: I fill “batch” within column “BATCH NUMBER” and open the window<br><br>We sometimes want to fill a field with a value that appears in several options (for example a batch name that doesn’t exist). As a result, UniField opens a new window to let us choose the right option. This step gives us the possibility to open this new window and select the right option. | <img src="https://github.com/hectord/testfield/blob/master/media/image39.png" width="400"/> <img src="https://github.com/hectord/testfield/blob/master/media/image40.png" width="400"/> |
| I tick all the lines<br>**Example**: I tick all the lines | <img src="https://github.com/hectord/testfield/blob/master/media/image28.png" width="400"/> |
| I validate the line<br>**Example**: I validate the line | <img src="https://github.com/hectord/testfield/blob/master/media/image29.png" width="400"/> |
| I click "TOOLTIP" on line:<br><br>**Example**: I click “Source Line” on line:<br><br>**:information_source:** : If you want to select a line, you can use “checkbox” in the tooltip field. You may select several lines at the same time.<br>**:information_source:** : If you want to select a line, you can use “option” in the tooltip field. | <img src="https://github.com/hectord/testfield/blob/master/media/image30.png" width="400"/> |
| I click _"TOOLTIP"_ on line and open the window:<br><br>**:information_source:** : Same step as before except that a window is open after clicking on the tooltip. | <img src="https://github.com/hectord/testfield/blob/master/media/image31.png" width="400"/> |

### Save values

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I store _"FIELD"_ in _"VARIABLE"_<br>**Example**: I store “Order Reference” in "ORDER_REFERENCE"<br><br><br><br>The value contained in this field can be used later in the scenario using this syntax: {{ORDER_REFERENCE}} in any text field. Here is an example to open this PO:<br>I click "Edit" on line:| <img src="https://github.com/hectord/testfield/blob/master/media/image32.png" width="400"/> <img src="https://github.com/hectord/testfield/blob/master/media/image33.png" width="400"/> |
| I store column _"COLUMN"_ in _"VARIABLE"_ for line:<br>**Example**: I store column “ORDER TYPE” in “ORDER_TYPE” for line:<br><br>The value contained in this field can be used later in the scenario using this syntax: {{ORDER_TYPE}} in any text field. The value contained in this variable is “Regular”. | <img src="https://github.com/hectord/testfield/blob/master/media/image33.png" width="400"/> |

### Debug

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I sleep<br><br>You can use this step to wait for a long period of time. <br>**:information_source:** : It’s useful if you want to check the current state of the interface.|-|
| I wait<br><br>Wait on the user for key press. |-|
| I wait _"XXX"_ seconds<br>**Example**: I wait "10" seconds<br><br>Wait on the user for key press. |-|


<!--

| Step                      | Interface                                   |
| -------------             |:-------------------------------------------:|
| I click on _"BUTTON"_<br>**Example**: I click on "New" | <img src="https://github.com/hectord/testfield/blob/master/media/image7.png" width="400"/> |
| I click on _"BUTTON"_ and open the window<br> **Example**: I click on “New” and open the window<br><br> **:warning:** : You must use this step when a window opens after clicking on the menu (as show here). Otherwise, your next step will be blocked. | - |
| I click on _"BUTTON"_ and close the window<br>**Example**: I click on “Save & Close” and close the window | <img src="https://github.com/hectord/testfield/blob/master/media/image13.png" width="400"/> |
| I click on _"BUTTON"_ until not available<br>**Example**: I click on “Update” until not available<br><br>This step is used when you have to wait on a process to complete. It’s the case in most of the import process. | - |
| I click on _"BUTTON"_ until _"CONTENT"_ in _"FIELD"_ | - |
| ... if a window is open<br>The step described before that is run only if a window has been opened. Otherwise we just skip it. | - |
| I click on _"BUTTON"_ and close the window if necessary | - |
| I click _"BUTTON"_ until I see: | <img src="https://github.com/hectord/testfield/blob/master/media/image14.png" width="400"/> |
| I click _"BUTTON"_ until I don’t see: | <img src="https://github.com/hectord/testfield/blob/master/media/image15.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image16.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image17.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image18.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image19.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image20.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image21.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image22.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image23.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image24.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image25.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image26.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image27.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image28.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image29.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image30.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image31.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image32.png" width="400"/> |
| -                         | <img src="https://github.com/hectord/testfield/blob/master/media/image33.png" width="400"/> |
-->



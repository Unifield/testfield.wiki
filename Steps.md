
### First steps

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I log on the homepage<br><br>**Example**: I go on the homepage | ![image1](https://github.com/hectord/testfield/blob/master/media/image1.png) |
| I log into _"INSTANCE_NAME"_ as _"USERNAME"_ with password _"PASSWORD"_<br><br>**Example**: I log into "HQ1" as "supply-manager" with password "1234" | ![image2](https://github.com/hectord/testfield/blob/master/media/image2.png) |
| I log into _"INSTANCE_NAME"_<br><br>**Example**: I log into _"HQ1"_ | ![image3](https://github.com/hectord/testfield/blob/master/media/image3.png) |
| I log out<br>**Example**: I log out | ![image4](https://github.com/hectord/testfield/blob/master/media/image4.png) |

### Synchronization

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I synchronize "INSTANCE NAME"<br><br>**Example**: I synchronize _"HQ1"_<br><br>**:information_source:** : You don’t need to be logged in when you synchronize. It will work anyway. | - |

### Go to the right interface

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I open tab menu _"TAB MENU NAME"_<br><br>**Example**: I open tab menu _"PURCHASES"_ | ![image5](https://github.com/hectord/testfield/blob/master/media/image5.png) |
| I open accordion menu _"ACCORDION NAME"_<br><br>**Example**: I open accordion menu _"Claim"_<br><br><br>**:warning:** : Don’t try to open an accordion that is already open | ![image6](https://github.com/hectord/testfield/blob/master/media/image6.png) |
| I open tab _"TAB NAME"_<br><br>**Example**: I open tab _"Nomenclature"_ | ![image7](https://github.com/hectord/testfield/blob/master/media/image7.png) |
| I click on menu _"MENU NAME"_ and open the window. <br>**Example**: I click on menu _"Purchase Order Follow-Up"_ and open the window<br>**:warning:** : You must use this step when a window opens after clicking on the menu (as show here). Otherwise, your next step will be blocked.<br><br>If you need to open submenus, separate the menu’s names by a "\|"<br>**Example**: I click on menu _"Theoretical Kit\|Theoretical Kit Item"_ and open the window | ![image8](https://github.com/hectord/testfield/blob/master/media/image8.png) ![image9](https://github.com/hectord/testfield/blob/master/media/image9.png) |
| I click on menu _"MENU NAME"_<br><br>**Example**: I click on menu _"Financial Accounting\|Journals\|Journals"_<br><br>If you need to open submenus, separate the menu’s names by a "\|". | ![image10](https://github.com/hectord/testfield/blob/master/media/image10.png) |

### Fill fields (outside a tabular format)

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I fill _"FIELD NAME"_ with _"VALUE"_<br>**Example**: I fill “Code” with _“MY_CODE”_<br><br>**:warning:** :  If you want to set a value in a select box you have to use the exact name as used in the interface.<br>**:warning:** : If you want to change the value of a checkbox you have to choose between “yes” and “no”. | ![image11](https://github.com/hectord/testfield/blob/master/media/image11.png) |
| I fill _"FIELD NAME"_ with _"VALUE"_ and open the window<br>**Example**: I fill "Supplier" with _"HQ1C1"_ and open the window<br><br>We sometimes want to fill a field with a value that appears in several options (for example: if we want to type 'HQ1' that could be translated to 'HQ1', 'HQ1C1' or 'HQ1C1P1'). As a result, UniField opens a new window to let us choose the right option. This step gives us the possibility to open this new window and select the right option) |  ![image35](https://github.com/hectord/testfield/blob/master/media/image35.png) ![image36](https://github.com/hectord/testfield/blob/master/media/image36.png)  |
| I fill "FIELD NAME" with table: <br![image37](https://github.com/hectord/testfield/blob/master/media/image37.png)<br>**Example**:<br> I fill "File to import:" with table:<br![image37](https://github.com/hectord/testfield/blob/master/media/image37.png)<br> **:warning:** : The first line has to be filled with letters in the right order (from left to right, from ‘A’ to ...).<br> **:warning:** : The dates have to use this format YYYY-MM-DD (for example: 2016-05-01).<br> **:warning:** : We don’t handle boolean values yet. This feature will come a bit later. | ![image12](https://github.com/hectord/testfield/blob/master/media/image12.png) |

### Click

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I click on _"BUTTON"_<br>**Example**:I click on "New" | ![image13](https://github.com/hectord/testfield/blob/master/media/image13.png) |
| I click on _"BUTTON"_ and open the window<br><br>**Example**: I click on "New" and open the window<br><br>**:warning:** : You must use this step when a window opens after clicking on the menu (as show here). Otherwise, your next step will be blocked. | ![image14](https://github.com/hectord/testfield/blob/master/media/image14.png) ![image15](https://github.com/hectord/testfield/blob/master/media/image15.png) |
| I click on _"BUTTON"_ and close the window<br>**Example**: I click on "Save & Close" and close the window | ![image16](https://github.com/hectord/testfield/blob/master/media/image16.png) |
| I click on _"BUTTON"_ until not available<br>**Example**: I click on "Update" until not available<br><br>This step is used when you have to wait on a process to complete. It’s the case in most of the import processes. | - |
| I click on _"BUTTON"_ until _"CONTENT"_ in _"FIELD"_ | - |
| ... if a window is open<br>The step described before that is run only if a window has been opened. Otherwise we just skip it. | - |
| I click on _"BUTTON"_ and close the window if necessary | - |
| I click "BUTTON" until I see:<br>**Example**: I click "Search" until I see:<br><br>When a process is asynchronous we have repeat an action until a new row appears in a table. You can do that with this step. It will wait until we reach the timeout set at runtime. | ![image36](https://github.com/hectord/testfield/blob/master/media/image36.png) |
| I click _"BUTTON"_ until I don’t see:<br><br> | - |
| I toggle on _"BUTTON"_<br>**Example**: I toggle on "STOCKABLE" | ![image17](https://github.com/hectord/testfield/blob/master/media/image17.png) |
| I toggle off _"BUTTON"_<br>**Example**: I toggle off "STOCKABLE" | ![image18](https://github.com/hectord/testfield/blob/master/media/image18.png) |
| I close the window | ![image19](https://github.com/hectord/testfield/blob/master/media/image19.png) |
| I click _"BUTTON"_ in the side panel<br>**Example**: I click "Auto POs creation" in the side panel<br><br>**:warning:** : You don’t have to open the side panel before clicking. We will open it automatically. | ![image20](https://github.com/hectord/testfield/blob/master/media/image20.png) |
| I click _"BUTTON"_ in the side panel and open the window<br>**Example**: I click "Source lines" in the side panel and open the window<br><br>**:warning:** : You don’t have to open the side panel before clicking. We will open it automatically.<br>**:warning:** : You must use this step when a window opens after clicking on the side menu (as show here). Otherwise, your next step will be blocked. | ![image21](https://github.com/hectord/testfield/blob/master/media/image21.png) ![image22](https://github.com/hectord/testfield/blob/master/media/image22.png) |

### Checks

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I should see _"CONTENT"_ in _"FIELD"_<br>**Example**: I should see "MSF OCG_HQ" in "Warehouse"<br><br>**:information_source:** : If you don’t want to type the whole text (or you don’t know it), you can use a wild card character: “*”.<br>**Example**: I should see "*OCG*" in “Warehouse” | ![image23](https://github.com/hectord/testfield/blob/master/media/image23.png) |
| I should see a text status with _"TEXT"_<br>**Example**: I should see a text status with "Purchase order '*' is validated."<br><br>**:information_source:** : If you don't want to type the whole text (or you don’t know it), you can use a wild card character: "*". | ![image24](https://github.com/hectord/testfield/blob/master/media/image24.png) |
| I should see in the main table the following data:<br><br>**Example**: I should see in the main table the following data: | ![image25](https://github.com/hectord/testfield/blob/master/media/image25.png) |
| I should see a popup with "TEXT"<br>**Example**: I should see a popup with "Analytic allocation is mandatory for this line: *".<br><br>**:warning:** : If you don’t want to type the whole text, you can use a wild card character: "*". | ![image26](https://github.com/hectord/testfield/blob/master/media/image26.png) |

### Tables

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I fill _"CONTENT"_ within column _"COLUMN"_<br>**Example**: I fill "MZ190-SUPZZZ" within column "COST CENTER" | ![image27](https://github.com/hectord/testfield/blob/master/media/image27.png) |
| I fill "CONTENT" within column "COLUMN " and open the window<br>**Example**: I fill “batch” within column “BATCH NUMBER” and open the window<br><br>We sometimes want to fill a field with a value that appears in several options (for example a batch name that doesn’t exist). As a result, UniField opens a new window to let us choose the right option. This step gives us the possibility to open this new window and select the right option. | ![image39](https://github.com/hectord/testfield/blob/master/media/image39.png) ![image40](https://github.com/hectord/testfield/blob/master/media/image40.png) |
| I tick all the lines<br>**Example**: I tick all the lines | ![image28](https://github.com/hectord/testfield/blob/master/media/image28.png) |
| I validate the line<br>**Example**: I validate the line | ![image29](https://github.com/hectord/testfield/blob/master/media/image29.png) |
| I click "TOOLTIP" on line:<br><br>**Example**: I click “Source Line” on line:<br><br>**:information_source:** : If you want to select a line, you can use “checkbox” in the tooltip field. You may select several lines at the same time.<br>**:information_source:** : If you want to select a line, you can use “option” in the tooltip field. | ![image30](https://github.com/hectord/testfield/blob/master/media/image30.png) |
| I click _"TOOLTIP"_ on line and open the window:<br><br>**:information_source:** : Same step as before except that a window is open after clicking on the tooltip. | ![image31](https://github.com/hectord/testfield/blob/master/media/image31.png) |

### Save values

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I store _"FIELD"_ in _"VARIABLE"_<br>**Example**: I store “Order Reference” in "ORDER_REFERENCE"<br><br><br><br>The value contained in this field can be used later in the scenario using this syntax: {{ORDER_REFERENCE}} in any text field. Here is an example to open this PO:<br>I click "Edit" on line:| ![image32](https://github.com/hectord/testfield/blob/master/media/image32.png) ![image33](https://github.com/hectord/testfield/blob/master/media/image33.png) |
| I store column _"COLUMN"_ in _"VARIABLE"_ for line:<br>**Example**: I store column “ORDER TYPE” in “ORDER_TYPE” for line:<br><br>The value contained in this field can be used later in the scenario using this syntax: {{ORDER_TYPE}} in any text field. The value contained in this variable is “Regular”. | ![image33](https://github.com/hectord/testfield/blob/master/media/image33.png) |

### Debug

| Step                      | Interface                                  |
| -------------             |:------------------------------------------:|
| I sleep<br><br>You can use this step to wait for a long period of time. <br>**:information_source:** : It’s useful if you want to check the current state of the interface.|-|
| I wait<br><br>Wait on the user for key press. |-|
| I wait _"XXX"_ seconds<br>**Example**: I wait "10" seconds<br><br>Wait on the user for key press. |-|


<!--

| Step                      | Interface                                   |
| -------------             |:-------------------------------------------:|
| I click on _"BUTTON"_<br>**Example**: I click on "New" | ![image7](https://github.com/hectord/testfield/blob/master/media/image7.png) |
| I click on _"BUTTON"_ and open the window<br> **Example**: I click on “New” and open the window<br><br> **:warning:** : You must use this step when a window opens after clicking on the menu (as show here). Otherwise, your next step will be blocked. | - |
| I click on _"BUTTON"_ and close the window<br>**Example**: I click on “Save & Close” and close the window | ![image13](https://github.com/hectord/testfield/blob/master/media/image13.png) |
| I click on _"BUTTON"_ until not available<br>**Example**: I click on “Update” until not available<br><br>This step is used when you have to wait on a process to complete. It’s the case in most of the import process. | - |
| I click on _"BUTTON"_ until _"CONTENT"_ in _"FIELD"_ | - |
| ... if a window is open<br>The step described before that is run only if a window has been opened. Otherwise we just skip it. | - |
| I click on _"BUTTON"_ and close the window if necessary | - |
| I click _"BUTTON"_ until I see: | ![image14](https://github.com/hectord/testfield/blob/master/media/image14.png) |
| I click _"BUTTON"_ until I don’t see: | ![image15](https://github.com/hectord/testfield/blob/master/media/image15.png) |
| -                         | ![image16](https://github.com/hectord/testfield/blob/master/media/image16.png) |
| -                         | ![image17](https://github.com/hectord/testfield/blob/master/media/image17.png) |
| -                         | ![image18](https://github.com/hectord/testfield/blob/master/media/image18.png) |
| -                         | ![image19](https://github.com/hectord/testfield/blob/master/media/image19.png) |
| -                         | ![image20](https://github.com/hectord/testfield/blob/master/media/image20.png) |
| -                         | ![image21](https://github.com/hectord/testfield/blob/master/media/image21.png) |
| -                         | ![image22](https://github.com/hectord/testfield/blob/master/media/image22.png) |
| -                         | ![image23](https://github.com/hectord/testfield/blob/master/media/image23.png) |
| -                         | ![image24](https://github.com/hectord/testfield/blob/master/media/image24.png) |
| -                         | ![image25](https://github.com/hectord/testfield/blob/master/media/image25.png) |
| -                         | ![image26](https://github.com/hectord/testfield/blob/master/media/image26.png) |
| -                         | ![image27](https://github.com/hectord/testfield/blob/master/media/image27.png) |
| -                         | ![image28](https://github.com/hectord/testfield/blob/master/media/image28.png) |
| -                         | ![image29](https://github.com/hectord/testfield/blob/master/media/image29.png) |
| -                         | ![image30](https://github.com/hectord/testfield/blob/master/media/image30.png) |
| -                         | ![image31](https://github.com/hectord/testfield/blob/master/media/image31.png) |
| -                         | ![image32](https://github.com/hectord/testfield/blob/master/media/image32.png) |
| -                         | ![image33](https://github.com/hectord/testfield/blob/master/media/image33.png) |
-->



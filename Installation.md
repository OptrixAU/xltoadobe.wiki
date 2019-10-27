## Install Python

First, ensure you have Python 2.7 or above installed (this script was developed on Python 3.7, but should be backwards compatible)

If you don't have it installed already, you can download it here - [[https://www.python.org/downloads/]]

## Install the Excel Reading module (xlrd)

Next, install the **xlrd** module.

_Windows Users: Please ensure that Python must have been added to your path for this to work. If not, see this post -  [[https://geek-university.com/python/add-python-to-the-windows-path/]]_

```
pip install xlrd
```

## Copy Files
Create a directory on your computer, and download this project into it. Strictly speaking you only need the .py file, although the samples are useful if you are learning.

## Prepare your Excel File & Template

Check out our [[Usage Guide]] on how to create your Excel spreadsheet and template.

## Run the app
Finally, open a terminal or command-prompt window (_Windows Users: See this article [[https://www.thewindowsclub.com/how-to-open-command-prompt-from-right-click-menu]]_)

The command is in the following format...

```
python xltoadobe.py <excelfile> <product>
```

So if you had an Excel file named MyDeck.xlsx (copied into the directory with your xmltoadobe.py file) and your template was drawn in Photoshop, you would write...

```
python xmltoadobe.py MyDeck photoshop
```

This would create the file **MyDeck.jsx** in the same folder as your Excel file. You would then open your template in Photoshop and run the script from **File | Scripts | Browse...** in the Photoshop menu.
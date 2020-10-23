## Design Document
### Environment
The application has been implemented using Python language and its libraries. PySimpleGUI library has been used for creating the GUI. nltk library has been used for various text preprocessing methods. matplotlib library has been used for plotting the histogram plots. Some standard Python libraries have also been used for other features.

### GUI
Application has a main window that provides options for selecting and editing text files and calculating results along with their display. Histogram plot opens up in a separate window every time the user hits the refresh button. In case a file address is not provided as input then a prompt window pops up. All the GUI components have been created using the PySimpleGUI library.

### Statistical Calculations
Various statistics are calculated with the help of utilities from the nltk library like tokenization, stop word removal, and lemmatization. Histogram plot of the 20 most frequent words is plotted using the matplotlib library.

### Keyword search
The keyword search feature expects a keywords text file containing words separated by newlines. It displays every line from the original text file containing at least one of the provided keywords.
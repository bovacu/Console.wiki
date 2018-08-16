# Console v1.1 Update
I have added a second button to the console with the text **custom**. This button is used to execute custom commands that now can be added to the console.

# How to add new commands
There's a new Interface called ConsoleCommands, you have to create a class and implement the interface in that class.

    public void exec(String command);
    public String getHeader();
    public List<String> getCommands();
    public List<String> getCommandsDescription();
    public List<String> getKeyWords();
    public String getLibraryName();

Those are the methods to override. The first one is where the main code of the command should go. The parameter should have the key word of the command and as much parameters as your command needs.

For example, if you want to make a command for the console to check if a file exists in the system, your command could look like this

    fileSearch C:/usur/myFile.txt

Where fileSearch is the header of the command and the rest values that you want to work with.

The method get commands is used to get all the operations available for a header. For example, I've created a library called jmath, and all the operations that are inside this library must start with jmath and then the operation.
Some of this operations are:
* jmath var -> creates a symbolic variable that saves a value
* jmath a(num : num : ...) -> adds as many numbers as there are inside parenthesis
* ...

The method getDescription() must contain the description of each operation, in the same order as the operations are stored in the getCommands() method.

The getLibraryName() method must just contain the name you want to give to your library, JMath for example.

Finally, an autocompletion system has been implemented, and it has a list of keywords to search in order to autocomplete.
This system is not mine, I have taken it from this page: https://stackabuse.com/example-adding-autocomplete-to-jtextfield/

The method getKeyWords() returns a List<String> with all the words that you want the console to remember and try to autocomplete while you write.

Finally, how to implement it. Lets suppose I have the class SearchFile implements ConsoleCommands created.
To add the class to the console:

        Console.generateGraphicWindow();
        Console.addConsoleCommand(new SearchFile());
        Console.addConsoleCommandKeywords();

If you are going to add more than one library, the Console.addConsoleCommandKeywords(); must be the last line to write.

# How to use the new Console
Basically like the old one, but if you want to execute a custom command, you have to press custom instead of run.
>[!Note] Why use files?
>
>Variables are volatile - once the programs ends they are forgotten.
>Files are non-volatile - they persist between program runs, we can use them to store important data, like user preferences and progress.

# Basics

>[!Warning] The Working Directoy
>As you *should know* the working directory is "where you are" in the file system, aka the file path you execute programs within.
>Any relative paths used in your program will be based on the working directory, which will change depending on where the program is run.
>As such you should avoid relative paths where able, and use absolute paths.

>[!Example] Building A Path
>```cs
>using System.IO;
>
>string folder = "data";
>string path = Path.Combine(folder, "scores.txt");
>
>Console.WriteLine(path); // Prints the path in the correct syntax for the OS, e.g. data/scores.txt on linux.
>```

>[!Example] Writing "All" Text
>```cs
>using System.IO;
>
>string path = "notes.txt";
>File.WriteAllText(path, "Remember the Deadline meow");
>```
>- The file is created if it does not yet exist
>- Existing content is replaced (<- used append if you want to add data)
>- The directory the file is in, must exist
>- The method closes the file before returning

>[!Example] Reading "All" Text
>```cs
>if (File.Exists(path)) {
>	string text = File.ReadAllText(path);
>	Console.WriteLine(text);
>}
>```
>`{cs} File.Exists(path)` checks that the file exists.
>`{cs} File.ReadAllText(path)` returns the content of the entire file.

>[!Example] Reading and Writing "lines"
>```cs
>string[] lines = {"Alex: 80", "Sam: 92"};
>File.WriteAllLines("scores.txt", lines);
>
>string[] savedLines = File.ReadAllLines("scores.txt");
>
>foreach (string lines in savedLines) {
>	Console.WriteLine(lines);
>}
>
>```

>[!Example] Appending to a File
>```cs
>File.AppendAllText("events.log", $"{DateTime.Now}: Application started{Environment.NewLine}");
>```
>The text is added to the *end* of the file.
>`{cs} AppendAllLines()` appends an array of lines, like with writing and reading.

>[!Example] Creating a Directory
>- Build the path for the new directory
>- Check that it doesn't already exist via `{cs} Directory.Exists(path);`
>- Use `{cs} Directory.CreateDirectory(path);` // Note calling this when the directory already exists is harmless
>  
>  ```cs
>  string folder = "data";
>string path = Path.Combine(folder, "scores.txt"); 
>Directory.CreateDirectory(folder);
>File.WriteAllText(path, "Alex:80");
>  ```

# Streams

Reading a complete file into memory is simple, but not ideal for large files.
- A stream read or writes data incrementally
- `{cs} StreamReader` reads text line by line.
- `{cs} StreamWriter` writes text without storing the whole file in one string.
- Streams hold resources such as OS level file handles.

>[!Example] Writing with `{cs} StreamWriter`
>```cs
>using (StreamWriter writer = new StreamWriter("events.log", append: true)) {
>	writer.WriteLine("Program Started");
>	writer.WriteLine("Waiting for Interupt");
>}
>```
>The file is closed automatically once execution exits the using block.
>
>```cs
>
>void LogStartup()  {  
>	using StreamWriter writer = new("events.log", append: true);  
>	writer.WriteLine("Program started");  
>	writer.WriteLine("Waiting for input");  
>} // writer is disposed here
>```
>The file is closed automatically once execution leaves the method.

>[!Example] Reading with `{cs} StreamReader`
>```cs
>using StreamReader reader = new("scores.txt");
>
>string? line
>while ((line = reader.ReadLine()) is not null) {
>	Console.WriteLine(line);
>}
>```
>`{cs} reader.ReadLine` returns null at the end of the file, so the temporary variable `{cs} line` is nullable

>[!Note] IDisposable
>A type implements IDisposable when its own resources that should be released deterministically.
>
>- Dispose closes file handles and releases other non-memory resources
>- `{cs} using` translates into cleanup that behaves like `{cs} try` / `{cs} finally`
>- Garbage Collection manages managed memory, not the timing of operating system resource cleanup.
>  
>>[!Warning] Do NOT Rely on Finalisation
>>A finaliser is not a reliable replacement for Dispose()
>>- Collection timing is not garunteed
>>- Open file handles can remain locked longer than expected.
>>- Resource Limits can be reached before garbage collection occurs.
>>- For a disposable object; the rule is to use it within a `{cs} using` scope.

>[!Warning] Common file handling related Exceptions
>`{cs} FileNotFoundException` :  The specified input file is unavailable.
>`{cs} DirectoryNotFoundException` : A parent directory does not exist
>`{cs} UnauthorisedAccessException` : The process lacks permission, or the target is not accessible.
>`{cs} IOException` : Another input/output failure occurred, locking the file.

>[!Example] Handle Expected I/O Failures
>```cs
>try {  
>	string text = File.ReadAllText(path);  
>	Console.WriteLine(text);  
>} catch (FileNotFoundException) {  
>	Console.WriteLine("The file does not exist.");  
>} catch (UnauthorizedAccessException) {  
>	Console.WriteLine("Permission was denied.");  
>} catch (IOException ex) {  
>	Console.WriteLine($"Could not read the file: {ex.Message}");  
>}
>```
>>[!Warning] Exception handling is not Input Validation
>>- Checked expected conditions that can be evaluated locally
>>- Check exceptions for failures you can expect and recover from
>>- Do not hide an exception with an empty catch
>>- Do not catch `{cs} Exception` when only one or 2 specific problems are expected.

# JSON / Structured Data

>[!Note] Why not plain text?
>A line such as
>`Alex,80,2026-12-14`
>depends on an agreed upon order and seperator.
>- Names can contain commas
>- The number and meaning of fields can change
>- Structured format preserves names and nested data

JSON is a file format for structured data.
- Objects use named properties
- Arrays contain multiple values
- Common primitive values include; strings, numbers, boolean's and null.
- The .NET type `JsonSerialiser` converts between C# objects and JSON.

>[!Example] Serialising and Saving Json
>```cs
>public class ScoreEntry {
>	public string name {get; set;} = "";
>	public int score {get; set;};
>}
>```
>Public readable and write-able values are straightforward to serialise.
>```cs
>using System.Text.Json;
>
>ScoreEntry entry = new ScoreEntry {
>	name = "Alex";
>	score = 80;
>};
>
>string json = JsonSerialiser.Serialise(
>	entry,
>	new JsonSerialiserOptions{WriteIndented = true});
>File.WriteAllText("score.json", json);
>```
>The above code produces score.json;
>```json
>{
>	"name": "Alex",
>	"score": 80
>}
>```
>This file can be inspected and edited with a text editor, and exchanged with other languages.

>[!Example] Loading and De-Serialising Json
>```cs
>string json = File.ReadAllText("score.json");
>
>ScoreEntry? loaded = JsonSerialiser.Deserialise<ScoreEntry>(json);
>
>if (loaded is null) {
>	Console.WriteLine("The file did not contain an entry");
>} else {
>	Console.WriteLine($"{loaded.Name}: {loaded.Score}");
>}
>```

>[!Example] Storing multiple Records
>```cs
>List<ScoreEntry> scores = new() {
>	new ScoreEntry {name = "Alex", score = 80};
>	new ScoreEntry {name = "Sam", score = 92};
>};
>string json = JsonSerialiser.Serialise(scores);
>File.WriteAllLines("scores.json", json);
>```
>A list becomes a Json Array.

>[!Example] Loading Multiple Records
>```cs
>string json = File.ReadAllText("scores.json");  
>List<ScoreEntry>? scores = JsonSerializer.Deserialize<List<ScoreEntry>>(json); 
> 
>foreach (ScoreEntry entry in scores ?? new List<ScoreEntry>()) {  
>	Console.WriteLine($"{entry.Name}: {entry.Score}");  
>}
>```

>[!Warning] Malformed or unexpected Data
>Reading a file does not guarantee that its contents have the expected structure.
>- Invalid JSON can cause `{cs} JsonException`
>- A valid JSON object can contain missing values.
>- A number can be outside an applications expected range
>- Validate De-Serialised objects before using them.

>[!Example] Handle Invalid JSON
>```cs
>try {
>	ScoreEntry? entry = JsonSerialiser.Deserialise<ScoreEntry>(json);
>} catch(JsonException ex) {
>	Console.Writeline($"Invalid JSON; {ex.Message}");
>}
>```



# program105
file_name = "sample.txt"
with open(file_name, "w") as f:
    f.write("Python is easy to learn.\n")
    f.write("File handling is important.\n")
    f.write("Practice makes perfect.\n")
with open(file_name, "a") as f:
    f.write("This line is appended.\n")
    f.write("End of file.\n")
with open(file_name, "r") as f:
    content = f.read()
print("File Content:\n", content)
lines = content.count("\n")
words = len(content.split())
chars = len(content)
print(f"Lines: {lines}, Words: {words}, Characters: {chars}")
word = "Python"
print(f"The word '{word}' occurred {content.count(word)} time(s)")

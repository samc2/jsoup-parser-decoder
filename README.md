# jsoup-parser-decoder
parse, decode jsoup files

this script decodes all jsoup files in the same directory as the script and prints the decoded file to a text files seperating each file by name

to write each file to a seperate txt file simply chane the writing block inside the loop:

output_filename = filename.replace('.jsoup', '.txt')
with open(output_filename, 'w', encoding='utf-8') as out:
    for line in output_lines:
        out.write(line.strip() + '\n')

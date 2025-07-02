# Purpose of Basic Commands
Basic commands establish the spaces for Environments to work.

# log(string)
log() takes in a file path wrapped in double quotes, and creates a file at that file path. This file should be a .txt, or function as one, for optimal results. The file path should be relative to the file that opened it. Opening another log file when one is already open closes that log file

# print(string)
print() logs the string provided as context to the open log.

# open(string)
open() opens another procedure at the given directory. The file path should be relative to the currently open procedure . That procedure is then completed before returning to the original procedure. If the opened procedure closed the log file, it is reopened and continued from the end of the file

# closelog()
closelog() takes in no context, and closes the currently open log.
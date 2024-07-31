The batch validator saves the results to a file with the extension .vv

By changing this to .vv1, .vv2 etc you can keep a history of the changes in the validation report.

For example

![image](https://github.com/user-attachments/assets/39fb6863-93b3-4deb-9464-2bcf4df5e711)

You could also add the version number of the validator to the file name so you know which version produced which report.

![image](https://github.com/user-attachments/assets/ae3c90d1-410a-4da6-8b8c-25f682be694d)

By using a json DIFF tool you csan see if there are any differences between the versions:

![image](https://github.com/user-attachments/assets/3d4fb8e4-2962-420f-93f9-c96a48e0b328)

The comparison of versions of the results file can also be automated using this [[vv-compare.js]]

![image](https://github.com/user-attachments/assets/94dda285-7f36-4c50-99a1-146bb5d9e8a5)

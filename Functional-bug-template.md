### Title
*A short description of the bug that becomes the issue title*  
e.g. Roslyn compiler assemblies are not copied to the bin folder on CI machine*

### Functional impact
*Does the bug result in any actual functional issue, if so, what?*  
e.g. If Roslyn compiler assemblies are missing, it will cause DirectoryNotFoundException when the request hits the web site.

### Minimal repro steps
*What is the smallest, simplest set of steps to reproduce the issue. If needed, provide a project that demonstrates the issue.*  

1. Create a web application project in VS 20115 targeting .Net framework 4.6
2. Build the project in VS
3. Check the bin folder in project folder

### Expected result
*What would you expect to happen if there wasn't a bug*  
e.g. Roslyn compiler assemblies are copied to Roslyn folder

### Actual result
*What is actually happening*  
e.g. Roslyn compiler assemblies are NOT copied to Roslyn folder

### Further technical details
*Optional, details of the root cause if known*  
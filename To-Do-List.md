1. Account for DNFs. Should be mentioned once when they occur or possibly mentioned in subsequent reports. Right now they are simply dropped from the viewer.

2. The most common cause for errors are name spellings so a lot of effort is spent fixing these. But if one slips through, data upload stops and clues about the location of the line are provided. Yet sometimes it's not the rider name. The rider's country and team are expected to be listed, and if not an error occurs. Those missing elements should actually be looked for in advance so an alert can be generated and the user can fix it. Otherwise, the reason for the upload to fail can be a bit mysterious.
Update on #2:
The problem with a missing nationality entry is fixed. User will be prompted to take a look and fix it. It does happen from time to time, but rarely. Still need to repeat for missing team entry. Only saw this once or twice in literally thousands of lines of stage result reports.

3. We have another utility--check_upload.pl--that can be run against any stage result file to check for errors. It might be nice to add directions for its use.
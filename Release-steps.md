* Update parameters.tex in doc/manual to the latest input parameters.
* Check gcc compilation on caen machine.
* Merge publicGithubDevelop into release branch via PR.
* Do release testing- make fixes in bugFix branch off release and merge into both 
  release and publicGithubDevelop branch.
* Create version-update (this is only required for major/minor version number but
  not for patch numbers) branch off release and update version in version file,
  Doxyfile, and doc/manual/manual.tex. Merge that branch into both release and
  publicGithubDevelop via PR. 
* Tag the release branch with the version number and update the tarball link in
  the website.
* Compile manual.tex and update manual-current-release.pdf in manual branch
  (this is for website linking).
 
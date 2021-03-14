![](https://dctacademy.com/wp-content/uploads/2016/12/install.jpeg)
  - Debian/ Ubuntu using apt:
    - ```sudo add-apt-repository ppa:castellanidavide/createstructure; sudo apt update; sudo apt install createstructure```
  - Linux using snap:
    - ```snap install createstructure; echo "alias createstructure='/snap/createstructure/current/bin/createstructure'" > ~/.bashrc```
    - Refresh terminal
  - Windows (using choco):
    - ```choco install createstructure=7.0```
    - ```createstrucure.exe -l``` <- for the login
  - Manual by source:
    - [install git](https://git-scm.com/download)
    - download the repo ```git clone https://github.com/createstructure/createstructure.git```
    - [install python3](https://www.python.org/)
    - [install pip3](https://www.python.org/)
    - install requirements.txt (in the core of the project): ```pip3 install -r requirements/requirements.txt```
    - create an alias
      - name: createstructure
      - attribute: python3 \<ABSOLUTE_PATH_OF_REPO>/bin/createstructure.py -t=\<TOCKEN> -s=\<ARRAY_OF_SOURCES> -o=\<(optional)_ORGANIZATION> -i=\<(optional)_FOLDERS_TO_BE_IGNORED_FROM_TEMPLATE>

  **Attention: replace <SOME_WORDS> with your values**
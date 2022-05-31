# Welcome to SWE 573 Wiki!

Researches and assignments will be shown here.  

#Term-project Deliverables

|Deliverable | Link |
|------------| ---------|
|Issues|[Issues](https://github.com/beratsert/bounswe573-2022/issues)|
|Requirement Elicitation : Questions|[Questions](https://github.com/beratsert/bounswe573-2022/wiki/Requirement-Elicitation-:-Questions)|
|Requirement Specification|[Requirements](https://github.com/beratsert/bounswe573-2022/wiki/Requirements-Specification)|
|UML Diagrams|[UML Diagrams](https://github.com/beratsert/bounswe573-2022/wiki/UML-Diagrams)|
|Mockup Screens|[Mockup Screens](https://github.com/beratsert/bounswe573-2022/wiki/Mock-up-Screens)|
|Project Plan|[Project Plan](https://github.com/beratsert/bounswe573-2022/wiki/Project-Plan)|
|Final Report|[Report](https://github.com/beratsert/bounswe573-2022/blob/main/deliverables/Project-Final-Deliverables-Report-ABERAT-SERT.pdf)|
|Deployment URI|[Deployment URI](https://colearning-app-59a9r.ondigitalocean.app)|
# Research and 1st Assignment

## Git as a version management system

>As a part of _Agile Software Development_, [git](https://git-scm.com) is a highly popular, _free_ and _open source_ version control system.  While developing software with team, it is possible for developers to work on same code pieces simultaneously; which means that while building new features, using same code blocks may generate **conflicts** that prevents features to run. To eradicate this problem, developers create different branches for different features and they find an environment to review the each other's code. Then, the new features merge into the **main branch** and if there is a conflict between codes, the system warns about the conflicts. Furthermore, *git* enables to log changes and create versions with tags, which means that developers revert back to old versions and commits via ***git***.

1. Creating a new branch.

```bash
  $ git branch [new-branch] [base-branch]
```

2. Create a new branch, get the content of current branch and switch in this branch.

```bash
  $ git checkout -b [new-branch]
```

3. Push the new branch.

```bash
$ git push origin [new-branch]
```

## Wikidata

> [*Wikidata*](https://www.wikidata.org/wiki/Wikidata:Main_Page) is free and open knowledge base for the storage of Wikimedia projects such as Wikipedia. Not only **humans** but also **machines** can view and manipulate the data. Furthermore, it is available under [CCO 1.0 License](https://creativecommons.org/publicdomain/zero/1.0/).

### API Support for Python

> [Wikibase Integrator](https://github.com/LeMyst/WikibaseIntegrator) is a tool for reading and writing to Wikibase with the APIs.

* Installation
```bash
python -m pip install --pre wikibaseintegrator
```

* Login Object

```python
from wikibaseintegrator import wibi_login

login_instance = wbi_login.Login(user='<bot user name>', pwd='<bot password>')
```

* Execute SPARQL queries

```python
from wikibaseintegrator import wibi_core

cat_sparql_query = '
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146. 
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}'

wbi_core.ItemEngine.execute_sparql_query(cat_sparql_query)
```


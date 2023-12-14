# Poradnik od Scrum Mastera

## Workflow

Tutaj mini instrukcja jak posługiwać się systemem kontroli wesji i issue trackerem (git i GitHub).

### Oznaczenie siebie jako osoby odpowiedzialnej za zmiany

Część projektu, którą chce się robić należy zaassignować na siebie. Po zrobieniu tego należy utworzyć brancha w systemie git, który będzie odzwierciedlał nazwą dodawaną funkcjonalność np. dla milestone "Rozwijanie skrótów" utworzenie brancha powinno wyglądać w ten sposób `git checkout -b expanding-shortcuts`. Issuesy najlepiej przypisywać na siebie według Milestone'ów i tworzyć jeden branch na pracę z issuesów. 

### Przekazanie zmian do weryfikacji

Po utworzeniu brancha można zacząć pracę nad zmianami -> po utworzeniu zmian z wykonywanego issue'sa powinno się dodać commit'a z nazwą opisującą dodane zmiany np. `git commit -m "Add documentation"`. Dodawane zmiany powinny przechodzić w systemie automatycznego budowania (ptaszek lub iks przy nazwie commita na githubie).

Po ukończeniu pracy nad wybranymi issuesami należy otworzyć Merge request z brancha z pracą do main'a oraz przypisać inną osobę do review (zarówno na issues'ach jak i na merge requescie). Osoba przypisana do review odpowiedzialna będzie za zweryfikowanie zmian oraz wykonanie merge'a brancha. Reviewer po zmergowaniu zmian zamyka issue'sa. 


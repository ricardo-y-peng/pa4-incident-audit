## Fault 1: data type
symptom: ValueError when run pytest
cause: the parse_line() function had  "latency_ms": int(parts[3]), where part[3] is "12.5", can't be converted into integer.
fix: replace int() with float()
prevent: always check data type

## Fault 2: unsorted down list
symptom: the down list shows a wrong order
cause: down list wasn't sort
fix: add a new line down = sorted(down) to sort down list
prevent: use sorted() for the list that needs to be sorted

## Fault 3: docker image
symptom: 1 warning found when running docker build - UndefinedVar: Usage of undefined variable '$SEED' (line 2)
cause: in the second line LABEL org.bytown.seed=$SEED, the variable SEED had not been defined before
fix: replace the order of second line LABEL org.bytown.seed=$SEED and the third line ARG SEED=22
prevent: always define/claim a variable before using it

## Fault 4: ports part of compose.yaml
symptom: docker compose config shows that services.linkwatch.ports must be a array
cause: the formatting(or datatype) of ports part of compose.yaml is wrong, it must be string
fix: turn it into list form of YAML
prevent: always remember that ports part in compose.yaml is list datatype

## Fault 5: matrix in ci.yml
symptom: matrix.python in matrix doesn't exist
cause: the variable name declaired is matrix.python-version
fix: replace matrix.python in matrix into matrix.python-version
prevent: always check variable reference

## Fault 6: no agent declaimed in Jenkinsfile
symptom: no agent is declaimed in the Jenkinsfile
cause: no agent is declaimed after keyword agent or in the stage
fix: replace agent non with agent any
prevent: always declaim agant after keyword agent or in the stage

## Fault 7: cache_valid_time error
synptom: ansible-lint site.yml shows that argument 'cache_valid_time' can't be converted into int
cause: "cache_valid_time: one hour" in site.yml
fix: replace one hour with 3600 which equals to one hour
prevent: always check data type for argument

## Fault 8: path variable in ansible
synptom: by comparing the output of cat group_vars/all.yml and the variables used in site.yml, found that {{app_folder}} is not defined in group_vars/all.yml
cause: all.yml doesn't define app_folder but app_dir
fix: replace {{app_folder}} with {{app_dir}} in the site.yml file
prevent: always use defined variable, and check if variable is defined in the group_vars/all.yml file

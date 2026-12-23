# Study Group Matcher

## overview

Write a program that reads a list of students and their courses, then creates study groups for each course

## Input File: `students.txt`

format:

```text
StudentID | Name | level=N | courses=CODE1,CODE2,....
```

one student per line


| Field     | Meaning                                              |
| --------- | ---------------------------------------------------- |
| ID        | unique student ID, such as `S01`                     |
| Name      | student name                                         |
| `level`   | a number from 1 to 5                                 |
| `courses` | one or more course codes, separated by commas        |

> Fields are separated by `|` <br>
> a student can take several courses

## Grouping Rules

1. each group is for one course and has 3 to 5 students
2. students join one group for each course they take
3. If a course has more than 5 students, split them into several groups of 3 to 5 for example, 7 students become 4 + 3, not 5 + 2 any split that follows the size rule is accepted
4. If a course has fewer than 3 students, don't make a group list them as unplaced

## Output Files


Your program reads `students.txt` and creates two files
### `groups.txt`


format:

```text
GroupID | CourseCode | StudentIDs
```

> give each group a unique ID: `G1`, `G2`, `G3`, ...


### `unplaced.txt`

format:

```text
StudentID | Name | unplaced courses
```

- list every student who could not be placed in at **least one** of their courses
- write each student once, followed by the courses they were not placed in comma-separated
- if everyone is placed in every course, leave the file empty


## Example

### Input (`students.txt`)

```text
S01 | Ahmed   | level=5 | courses=CS101
S02 | Mona    | level=2 | courses=CS101
S03 | Omar    | level=3 | courses=MATH201
S04 | Salma   | level=1 | courses=MATH201
S05 | Youssef | level=4 | courses=ALG204
S06 | Khaled  | level=2 | courses=SWE301
S07 | Laila   | level=4 | courses=SWE301
S08 | Farah   | level=3 | courses=SWE301
S09 | Walid   | level=2 | courses=PHYS101
S10 | Nada    | level=4 | courses=SWE301
S11 | Nour    | level=3 | courses=CS101,MATH201,SWE301
S12 | Karim   | level=4 | courses=CS101,MATH201,SWE301
S13 | Hany    | level=3 | courses=ALG204,PHYS101
S14 | Ali     | level=2 | courses=CS101,MATH201,SWE301
S15 | Dina    | level=3 | courses=CS101,SWE301
```

### Output (`groups.txt`)
> This is one valid answer your groups may differ
```text
G1 | CS101 | S01, S02, S11
G2 | CS101 | S12, S14, S15
G3 | MATH201 | S03, S04, S11, S12, S14
G4 | SWE301 | S06, S07, S08, S10
G5 | SWE301 | S11, S12, S14, S15
```

### Output (`unplaced.txt`)

```text
S05 | Youssef | ALG204
S09 | Walid | PHYS101
S13 | Hany | ALG204, PHYS101
```

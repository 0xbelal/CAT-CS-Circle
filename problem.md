# Campus News Spread

> **Note:** You do not need to solve this problem with the best approach. The goal is to see how you think, so show us your reasoning and how far you got. A fully correct solution is not required.
>
> **The use of any AI tool is strictly prohibited.**

## The Problem

A university student is well-known among their classmates for sharing interesting news and updates about almost everything. Their friends are never surprised when they hear, "I have some news to share!"

One day, a student decided to share an important announcement with a large number of people through `m` different university clubs.

Two students are considered connected if they belong to at least one common club.

Initially, one student receives the announcement and shares it with all their connected students. Everyone who receives it continues sharing it with their connected students, until no more students can receive it.

For each student, determine how many students will eventually hear the announcement if that student is the only one who initially receives it.

## Input

Standard input.

- The first line contains two integers `n` and `m`: the number of students and the number of clubs.
- Then `m` lines follow. Each line starts with an integer `kᵢ`, followed by `kᵢ` distinct integers representing the students belonging to that club.
- The sum of all `kᵢ` does not exceed `2 × 10^5`.

## Output

Print `n` integers, where the `i`-th integer is the number of students who will eventually hear the announcement if student `i` is the only one who initially receives it.

## Example

### Input

```text
7 5
3 2 5 4
0
2 1 2
1 1
2 6 7
```

### Output

```text
4 4 1 4 4 2 2
```
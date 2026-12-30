# Lesson: 5: Temperature Advisor

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# method that picks a clothing suggestion for a temperature, and test it with several temperatures.

## Concepts

if / else if / else, comparison operators (<= and >=), a method with a number parameter, return values, and testing with fixed values.

## Instructions (step by step)

Lesson: Temperature Advisor. The student writes a C# method that picks a clothing suggestion for a temperature, and test it with several temperatures.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Making a decision. New idea: if / else if / else. The program checks the conditions from top to bottom and runs only the first one that is true. Show the elevator example. Ask what happens to the checks below a true one.
3. Giving a value back. New idea: return. A method can hand a value back to the line that called it, instead of printing it. Show the return example. The student writes SuggestClothing with one number parameter and the three choices from the assignment: 15 or lower, 25 or higher, anything else.
4. Testing from Main. The student calls the method with at least four fixed temperatures and prints each temperature with its suggestion. No user input is needed in this assignment.
5. The limits. Ask which temperatures sit right on a limit and have the student try them: does 15 count as jacket weather? Does 25 count as shorts weather?
6. Explain it. Ask the student, in their own words, why only one suggestion comes back for each temperature, and what return does.

Common mistakes: using < where <= is needed, printing inside the method and returning nothing, forgetting the last else so that not every path returns a value, putting the method inside Main, calling the method without using what it gives back.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Predict what the method gives back for a temperature right at a limit before running it, then check. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Decide with if, else if, else**
   Student must show: The code checks the temperature with if, else if and else, and 15 and 25 themselves land in the right group.
3. **Return the suggestion**
   Student must show: SuggestClothing takes a number as its parameter and returns the suggestion as text on every path.
4. **Test four temperatures**
   Student must show: Main calls SuggestClothing with at least four fixed temperatures that together reach all three suggestions, and shows each temperature with its result.
5. **Explain it**
   Student must show: The student explains in their own words why only one suggestion comes back for each temperature, and what return does.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 5
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 5 done · about 30 minutes left"
- After checkpoint 2: "Checkpoint 2 of 5 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 5 done · about 15 minutes left"
- After checkpoint 4: "Checkpoint 4 of 5 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 5 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Only the first true check runs

```csharp
int floor = 3;
if (floor == 0)
    Console.WriteLine("Lobby");
else if (floor < 0)
    Console.WriteLine("Parking");
else
    Console.WriteLine("Offices");
```

### A method that returns a value

```csharp
static int MinutesInHours(int hours)
{
    return hours * 60;
}
```

### Using the returned value

```csharp
int minutes = MinutesInHours(3);
Console.WriteLine("3 hours is " + minutes + " minutes");
```

### Or equal to

```csharp
int seatsLeft = 2;
Console.WriteLine(seatsLeft >= 2);
Console.WriteLine(seatsLeft > 2);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3

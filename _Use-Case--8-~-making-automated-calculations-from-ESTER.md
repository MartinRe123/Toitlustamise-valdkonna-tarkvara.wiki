.**Functional requirements covered:**

8. The application should get the number of patients and special specifications if the patients (needs pured meal, is diabetic) from [ESTER] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_What-is-ESTER%3F) for calculating the whole amount of meals of a certain day

**Primary actor:** application itself

**Preconditions:** ESTER works properly

**Success scenario:** 

1. The application gets the data of patients (age, preference about food, hospital section)
2. The application uses the data to fill the numbers at diet table

**Alternative scenario(s):**

***a)ESTER doesn't work properly***

1. The application can't get any data from ESTER
2. No numbers will be added to the diet table

***b) The data is "unknown"

1.The data from ESTER won't match by hospital section or food preferences

**Related issue:** [Getting information from ESTER] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/29)
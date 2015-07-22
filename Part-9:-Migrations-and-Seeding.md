Q1: What is the method that created the initial values in the database?

A: The "Seed" method was used to create the initial values in the database.

Q2: Why is it important to ensure that records are added only when they do not already exist? Under what conditions would records already exist?

A: It is important to ensure that records are only added when they do not already exist because otherwise every time the database is run, it will create copies of the seeded values at run time, and allow copies to be made when a person adds a movie to the list. Records would already exist if you have run the database already at least once with a Seed method initializing values, or if values were manually added before the database was used.

Q3: What two methods must you run to migrate your database both forward and backward?

A: The "Up" and "Down" methods will migrate the database forward and backwards.
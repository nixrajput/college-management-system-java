# College Management System

A Desktop Application for managing a `college` data. It's developed using `Java` programming language & `MySQL` database.

## DB Structure
<img src="/screenshots/db_structure.png" align="center" alt="img" />

## Screenshots

### Screenshot 1
<img src="/screenshots/1.png" align="center" alt="img" />

### Screenshot 2
<img src="/screenshots/2.png" align="center" alt="img" />

### Screenshot 3
<img src="/screenshots/3.png" align="center" alt="img" />

### Screenshot 4
<img  src="/screenshots/4.png" align="center" alt="img" />

### Screenshot 5
<img src="/screenshots/5.png" align="center" alt="img" />


## Run

You need JDK 11 or newer, a MySQL server, and Apache Ant or NetBeans.

1. Create a MySQL database with the tables of the picture under [DB Structure](#db-structure). This repo has no SQL script for them.
2. Write your database name, user and password into `src/repository/DBConnection.java`. The app connects to `localhost:3306`.
3. Build and start the app:

   ```bash
   ant jar
   java -jar dist/CollegeManagementSystem.jar
   ```

The build and the connection were tested in December 2026 with JDK 17 and MySQL 8.4. The screens were not tested then.

## Contributing

Contributions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) lists the checks that a PR has to pass. Bugs and ideas go to [Issues](https://github.com/nixrajput/college-management-system-java/issues). Vulnerabilities follow the [security policy](https://github.com/nixrajput/.github/blob/main/SECURITY.md).

## License

Licensed under the BSD 3-Clause license. See [LICENSE](LICENSE).

## Connect With Me

[Website][website] | [GitHub][github] | [Facebook][facebook] | [Twitter][twitter] | [LinkedIn][linkedin] | [Instagram][instagram]

[github]: https://github.com/nixrajput
[website]: https://nixlab.co.in
[facebook]: https://facebook.com/nixrajput07
[twitter]: https://twitter.com/nixrajput07
[instagram]: https://instagram.com/nixrajput
[linkedin]: https://linkedin.com/in/nixrajput

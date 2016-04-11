All people who competed in 2015:

`SELECT * FROM Competitions JOIN Results ON Results.competitionId=Competitions.id WHERE year=2015 GROUP BY Results.personId` 19421 rows

All (people, competition) pairs were in 2015:

`SELECT * FROM Competitions JOIN Results ON Results.competitionId=Competitions.id WHERE year=2015 GROUP BY Competitions.id, Results.personId` 37165 rows

Find statistics about competitions delegated: <https://github.com/cubing/worldcubeassociation.org/issues/137>
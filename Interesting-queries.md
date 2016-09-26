All people who competed in 2015:

`SELECT * FROM Competitions JOIN Results ON Results.competitionId=Competitions.id WHERE year=2015 GROUP BY Results.personId` 19421 rows

All (people, competition) pairs were in 2015:

`SELECT * FROM Competitions JOIN Results ON Results.competitionId=Competitions.id WHERE year=2015 GROUP BY Competitions.id, Results.personId` 37165 rows

Find statistics about competitions delegated: <https://github.com/thewca/worldcubeassociation.org/issues/137>

`SELECT Persons.name, RanksAverage.worldRank, RanksSingle.worldRank, RanksAverage.eventId FROM Persons, RanksAverage JOIN RanksSingle ON RanksAverage.personId=RanksSingle.personId WHERE RanksAverage.personId = Persons.id AND RanksAverage.eventId = RanksSingle.eventId AND RanksAverage.worldRank = RanksSingle.worldRank ORDER BY `RanksAverage`.`worldRank``

All persons who's World Rank is the same for their single and average for any event. 
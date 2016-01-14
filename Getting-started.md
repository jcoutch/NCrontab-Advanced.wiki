To get started with using NCrontab.Advanced, [include the Nuget package](https://www.nuget.org/packages/NCrontab.Advanced) in your project, and add the following:

    using NCrontab.Advanced;
    using NCrontab.Advanced.Enumerations;

To parse a cron string using default cron strings (i.e. what base NCrontab supports):

    var cronInstance = CrontabSchedule.Parse("* * * * *");

To parse a cron string using a different format:

    var cronInstance = CrontabSchedule.Parse("* * * * * *", CronStringFormat.WithSeconds);

To get the next instance of a date:

    var cronInstance = CrontabSchedule.Parse("* * * * *");
    var input = DateTime.Parse("2015-01-01 00:00:00");
    var nextOccurrence = cronInstance.GetNextOccurrence(input);

To get all instances between a range:

    var cronInstance = CrontabSchedule.Parse("* */4 * * *");
    var start = DateTime.Parse("2015-01-01 00:00:00");
    var end = DateTime.Parse("2015-01-02 00:00:00");
    var nextOccurrence = cronInstance.GetNextOccurrences(input);

There are additional samples that you can play around with over at [.NET Fiddle](https://dotnetfiddle.net/go2JuS)!
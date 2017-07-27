After setting up the rake task, you need to run following command in the console to tell Whenever to start running your periodic tasks:

    whenever --update-crontab

You should see a result along the lines of:

    [write] crontab file updated

If you want to check that the gem correctly scheduled your cron task, you can use the command “crontab -l” to list all cron tasks.

    crontab -l

link: http://eewang.github.io/blog/2013/03/12/how-to-schedule-tasks-using-whenever/
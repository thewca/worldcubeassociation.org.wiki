Current expenses:

- **production server**: 1 AWS EC2 t2.medium instance on demand*, which comes out to $0.047 / hour * 24 hours / day * 30 days / month = $33.84 / month.
- **production database**: 1 AWS RDS db.t2.small, which comes out to $0.034 / hour * 24 hours / day * 30 days / month = $24.48 / month.

- **staging server**: 1 AWS EC2 t2.medium instance on demand*, which comes out to $0.047 / hour * 24 hours / day * 30 days / month = $33.84 / month.
- **Tarsnap**: ??
- **Amazon SES**: ??
- **CloudFront CDN**: ??
- **Google Domains**: ??
- **HTTPS**: ??

The unknowns are all pretty minor (they all add up to less than $50 per year) expenses.

*We could potentially save a lot of money by getting a reserved instance (instead of on demand), but that does lock us into that particular instance for one or three years.

We could also investigate other cloud service providers (but we'd need to find a good alternative to Amazon SES). For example, DigitalOcean might actually be cheaper for our purposes.

When worldcubeassociation.org is run by a nonprofit, we'll be able to get free-for-nonprofits versions of various services. In particular, I am interested in New Relic and Google Apps (the latter would allow us to automate membership of our various mailing lists, such as board@ and delegates@).

## generating cost reports

go to https://console.aws.amazon.com/billing/home?region=us-west-2#/costexplorer
and click Launch Cost Explorer.

On the advanced options > include costs related to uncheck "Credits".

The rest behaves as you would expect 

some example decent configs are 
 - under time range put in some forcast
![](blob:http://imgur.com/ab6ca504-8aa9-4541-ad41-91ad4f2e5ad0)
 - grouping costs by instance type
![](http://i.imgur.com/yC1GIPA.png)
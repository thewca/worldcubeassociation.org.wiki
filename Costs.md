Current expenses:

- **production server**: ~~1 AWS EC2 t2.medium instances on demand*, which comes out to $0.047 / hour * 24 hours / day * 30 days / month = $33.84 / month.~~ **NOTE** To deal with [#1434](https://github.com/thewca/worldcubeassociation.org/issues/1434), we've upgraded to a t2.large on demand*, which comes out to $0.094 / hour * 24 hours / day * 30 days / month = $67.68 / month. It remains to be seen if we'll still with this upgraded server, or come up with a software solution to allow us to downgrade to a cheaper server.
- **production database**: 1 AWS RDS db.t2.small, which comes out to $0.034 / hour * 24 hours / day * 30 days / month = $24.48 / month.

- **staging server**: 1 AWS EC2 t2.medium instances on demand*, which comes out to $0.047 / hour * 24 hours / day * 30 days / month = $33.84 / month.
- **Tarsnap**: ??
- **Amazon SES**: ??
- **CloudFront CDN**: ??
- **Google Domains**: ??
- **HTTPS**: ??

The unknowns are all pretty minor (they all add up to less than $50 per year) expenses.

*We could potentially save a lot of money by getting a reserved instance (instead of on demand), but that does lock us into that particular instance for one or three years.

We could also investigate other cloud service providers (but we'd need to find a good alternative to Amazon SES). For example, DigitalOcean might actually be cheaper for our purposes.

When worldcubeassociation.org is run by a nonprofit, we'll be able to get free-for-nonprofits versions of various services. In particular, I am interested in New Relic and Google Apps (the latter would allow us to automate membership of our various mailing lists, such as board@ and delegates@).
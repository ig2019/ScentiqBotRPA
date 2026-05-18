Scentiq Smart Stock Monitor (SSM) Bot

The SSM Bot is an unattended UiPath RPA bot that automates daily inventory monitoring for Scentiq's artisan perfume catalogue. 
It reads stock, sales, and supplier data each morning, applies seasonal demand multipliers to dynamically adjust reorder thresholds, 
and classifies each perfume as Critical, Warning, or Safe. Perfumes with zero sales in the past 60 days are flagged as dead stock. 
The bot groups actionable alerts by supplier and sends each perfumer a personalised restock email with an auto-generated purchase 
order attached for any critical items, while a separate dead stock summary is emailed to the marketing team. Invalid supplier emails
are automatically rerouted to a default inventory inbox. Built-in retry logic, duplicate suppression, and timestamped execution logs
ensure the bot runs reliably as a scheduled daily process.

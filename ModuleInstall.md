# Magento 2 Module Install

## Requirements

* [Elasticsuite](https://www.github.com/smile-sa/elasticsuite) 2.3.3 or higher
* Magento 2.1.x or higher

**⚠️ Magento 2.0.x is not supported**.

## Install ElasticSuite for Retailer through composer :

```bash
composer require smile/elasticsuite-for-retailer
```

## Enable the module and run ElasticSuite for Retailer setup:

```bash
bin/magento module:enable Smile_Seller Smile_Offer Smile_Retailer Smile_Map Smile_StoreLocator Smile_RetailerOffer
bin/magento setup:upgrade
```

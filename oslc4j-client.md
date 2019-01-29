## Introduction

This is the new OSLC4J client API that decouples OSLC client applications from Wink. The goals of this new client are:

* Provide a simpler, more flexible, easier to use, and more reliable OSLC Java client API
* Reduce the OslcClient footprint
* Eliminate any dependency on the retired [Apache Wink](https://svn.apache.org/repos/infra/websites/production/wink/content/index.html) framework
* 

## OSLC4J Client Architecture

OslcClient provides access to OSLC resources for Java client applications including CRUD methods (including support for request headers and media type), and methods to lookup discovery resources (creation factory, query capability, etc.) from a ServiceProviderCatalog and its ServiceProviders. 
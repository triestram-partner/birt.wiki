# What is this?

This is a fork of Eclipse BIRT.
To be precise, it is a fork of https://github.com/eclipse/birt.

The Eclipse BIRT project is a top-level Eclipse project (see https://www.eclipse.org/birt). As its name says, it is a Business Intelligence and Reporting Tool.

# Why this fork?

In my case, in our company we are only using the "reporting" style: We are using BIRT to connect to an Oracle database, collect and aggregate data and create printable reports - most of the time in PDF format, but sometimes also Microsoft Excel or Word files.

## Historical background

The official Eclipse site seemed a bit abandoned for about 5 years until 2019.

In 2018/2019 we gave up waiting for improvements or bug fixes  to make it into the next release and decided to have our own open source repository.

The goal was to have a reliable solution for "classical" JDBC database reporting in our commercial products.

The predecessor of this repository started as a fork of https://github.com/flugtiger/birt, because at that time this was the only usable version we could find.

It turned out that using a fork of a fork is not a good idea,
so we created this repository as a direct fork of the official repository, but using the already modified code base.

The branch we are using is the `tup_main` branch, not the `master` branch.

## Important

Please note that the situation of the Eclipse BIRT project has **improved significantly** since ~ 2019.
The official [BIRT repository](https://www.eclipse.org/birt) is very usable again for production,
and it works with Java 17.

## Properties of this fork

So this fork concentrates on those features which we actually use:

 - Fetching data from an Oracle database
 - Creating PDF output
 - Creating Word output
 - Creating Excel output

Other features like charting or other data sources have low priority here.

# Notable differences in comparison to the "official" BIRT

We are using the `tup_main` branch here.

This branch of this fork contains some features which are not available in `master` branch of the official repository.
So some of your reports might look a bit different when you are using this version.

The differences are explained on this page: [Notable Differences](NotableDifferences)

# Further information

We do not offer any help or support for this fork.
T&P customers should contact our hotline as usual.

For questions regarding the official BIRT (building, integration, usage),
please see the [official BIRT's web site](https://github.com/eclipse/birt).

For developing BIRT reports, besides that weib site, consider looking at [Stackoverflow](https://stackoverflow.com).

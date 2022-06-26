# Introduction

This guide intended to provide insights into internal working of data store.

# Concept

In JAVA there are many options to store the data via Properties file, Serialization API and Databases. But there are very little third party API to provide implementation for persistent queues. 

Datastore is developed to provide FIFO and LIFO persistent queues the following goals.

* Provide simple API to read, write and delete the data
* Data hash is checked and length before providing the data to application
* Make best efforts to retain the last written data even under abrupt power off conditions.


# Design










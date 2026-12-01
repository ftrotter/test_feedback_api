Implement Test
===============

I would like to run an implementation of a test protocol that allows for command-line execution, roughly speaking, that corresponds to the contents of the Feedback API documented here: https://github.com/ftrotter-gov/CMSPayerEndpointSeed/blob/main/docs/npd-how-did-it-go-api.md

A little API tool allows me to have a clear command that looks in the .env for the API key it needs and also for the reporting URL it's reporting against. Look in env.example for the structure of how that file will be, and then, looking in that tool, construct a command-line tool that is compatible with the documentation link.

There should be two modes of operation:
1. You type in only the arguments that you want to have going into the JSON as command-line arguments.
2. I'd like to have the capacity to identify an existing JSON file that you just manually set up.
   
In the repository, we'll create a directory called "JSON reports" and have some example reports that you might go through, so that we can just run the command-line tool, use the API key, submit to the URL, but use the JSON file (or some permutation of a different JSON file) as the payload.

Implement this in python. One merged tool that uses arguments to differentiate between the two modes. 

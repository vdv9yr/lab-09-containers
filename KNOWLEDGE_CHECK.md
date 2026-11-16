# Lab 09: Knowledge check

**Answer each question below it, in your own words, in one to three sentences.** Replace the `...` below **Your answer:** with your text.

## 1. Credentials in the image?

Assume you want to share your image with others and make it publicly available on `ghcr.io`, so that anyone can pull it and run the analysis. A teammate suggests adding `COPY .aws /home/app/.aws` to the `Dockerfile`, so that nobody has to type `-v ~/.aws:/home/app/.aws:ro` any more. (This is a thought experiment: keep your own package private.)

**Your answer:** Give two reasons why this is a bad idea. Think of who could then read your credentials, and of what happens when your Learner Lab session ends.

It is a bad suggestion because anyone with access the the image could see my credentials. It's not secure at all. Additionally. because we're using learner lab, the credentials are temprorary, so copying them doesn't really help. It needs to be supplied at runtime. 

## 2. Where did the Atlas password come from?

In Step 4, you ran the analysis once with `-v ~/.aws:/home/app/.aws:ro` only, without the three `-e` options. The container still wrote to your Atlas cluster.

*Hint:* Read `get_atlas_settings()` in `src/book_analysis/analyze.py`.

**Your answer:** Explain, step by step, where the container found the Atlas settings in that run.

When the container ran without the 3 MongoDB env variables, get_atlas_settings() checked for MONGODB_ATLAS_URL in the envt and it was not set. So it used boto3 to retrieve the mongodb_credentials parameter, requested decryption. The the container could access Parameter Store because I mounted my personal AWS credentials into it. The function parsed the returned JSON to get the Atlas URL, user, and password. Connect() passed them to MongoClient for the db connection. 

## 3. Same tag, different image

Run `docker images book-analysis`, and note the image ID of `book-analysis:0.1.0`. Then change the `description` in the `LABEL` of your `Dockerfile`, build again with the same command, `docker build -t book-analysis:0.1.0 .`, and run `docker images book-analysis` again.

**Your answer:** Paste the image ID from before and after the rebuild. Why is it a problem for someone who uses your image that `0.1.0` now names a different image, and what should you have done instead?

Before: 129ec0643181
After: 6fcbc8602187

Changing it made Docker build a new img with a different image ID, even though I used the same tag 0.1.0. This is problematic because pulling the same tag at different times could equal receiving different image contents. So you can't reproduce results or know exactly which version anyone is using. It's better to assign the changed image a new version tag, such as 0.1.1, for clarity. 

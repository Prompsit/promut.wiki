# ProMut from scratch

The landing page of ProMut invites people with no technical knowledge of neural machine
translation to use it and sums up some of the features of the tool, the project it is related to and
what further supporting materials we recommend. It also has a link to the code on Github,
acknowledgement to MarianNMT, a link to MultiTraiNMT project website and a Log in button:

<img alt="ProMut Homepage" src="https://github.com/Prompsit/ProMut/raw/master/wiki/home.png" width=600 />

Access to ProMut is very simple: only a Google account is required and the user will be in. There are 4 profiles of users: Beginners (default access to all basic features), Experts (access to basic and advanced features without administration rights), Researchers (same access as Experts but expanded training time and maximum amount of sentences used for training) and Admins (full access to all features). By default, users will access as Beginners and Admins will be able to upgrade them to Experts, Researchers or Admins. 

Once in, depending on the profile, users will have a menu to access all the features that have been developped available for each profile. Under the menu, users will meet Nile, the guide to ProMut, who will introduce users to the different features and further explain some of them if called. User profile and a Sign out button is also on this side of the screen. We show an Admin profile menu with all possible features enabled versus a Beginner profile with some of them restricted:

<img alt="ProMut User menu comparison" src="https://github.com/Prompsit/ProMut/raw/master/wiki/menu.png" width=250 />
<img alt="ProMut User menu comparison" src="https://github.com/Prompsit/ProMut/raw/master/wiki/menu_admin.png" width=250 />

Experts and Researchers menu is as the Admin without the Admin section in the menu. From this moment on,
users will be able to start interacting with ProMut.

## Basic features

The first set of features were created to let users preview available corpora and engines and use them to translate texts and documents, inspect how translation is done, compare engines and evaluate machine translation output.

### Data

ProMut needs corpora in the form of parallel data (e.g. an English-French document where all sentences from English has been translated into French) to learn from. Beginners will be able to access the Data section to see which corpora are available as Public corpora. Then, they can add them to their own corpora section called Your corpora. A lot of interesting information is given per corpus regarding size, languages, domain, date of upload, description, etc:

<img alt="ProMut Data section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/data.png" width=600 />

Previewing, downloading and grabbing corpora is possible as part the basic options for Corpora. Preview can be done as individual files (a sample of the sentences in one language or a sample of the sentences in the other language) but also as parallel data (pairs of source and target sentences one being translation of the other) as in the following screenshot:

<img alt="ProMut Data preview" src="https://github.com/Prompsit/ProMut/raw/master/wiki/corpus_preview.png" width=600 />

We will see later that, as part of advanced features, uploading corpora is enabled for Experts, Researchers and Admins profiles. After uploading a corpus, if decided by the user, it can be shared so that all profiles will be able to see it in the Public corpora section.

### Engines

As well as for Data, there is a library of Engines in ProMut, that is, already available machine translation systems that have been trained and shared. Here, Beginners can see Public engines and grab them to make them part of their own engines (Your Engines). They will use them to translate, inspect or compare different machine translation systems. Here also, a lot of interesting information is provided for each engine: language pair, description, trainer, automatic score, etc.

<img alt="ProMut Engines section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/engines.png" width=600 />

Of special interest are also the actions allowed: seeing the full training log of an engine, downloading the model, downloading the corpora it was trained with, grab or remove the engine. The training log will keep users busy and excited about the engine details! Begginers ware only allowed to inspect the training log, Experts, Researchers and Admins will be able to Resume the training of an engine.


### Translate

With the available engines in the Your engines section, all users will be able to copy and paste a bunch of sentences and translate them using one of those engines. You will get the resulting translation in the text box and be able to make a TMX out of the whole translation, that is, save in a standard format pairs of source and target sentences translated in this section. Documents are also allowed as input and, as ouput, you can get same document format or, again, a TMX.

<img alt="ProMut Translate section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/translate.png" width=600 />

Concatenating engines, and their translations is also a feature implemented for this section.

<img alt="ProMut Translate concatenate" src="https://github.com/Prompsit/ProMut/raw/master/wiki/translate_concat.png" width=600 />

### Inspect

There are several options in this section all aimed at seeing the inside of the translation engines at work. The first one, allows users to input a sentence and see it at different steps of processing by a particular engine: pre-processed input, hypothesis generation (n-best), pre-processed output and final output.

<img alt="ProMut Inspect section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/inspect.png" width=600 />

Users will also be able to compare engines sharing the same language pair to see the differences.

<img alt="ProMut Compare section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/compare.png" width=600 />

### Evaluate

As a final step, users will be able to evaluate the output of machine tranlation compared to other machine translated texts or to professional translators, one or more. Evaluation in ProMut provides automatic metrics very popular in the machine translation field at document level and at sentence level as well a as a way to see the sentences along with their individual scores. All these results can be also be downloaded in a spreadsheet.

<img alt="ProMut Evaluate section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/evaluate.png" width=600 />

## Advanced features

Some advanced features were also developed for Expert, Researcher and Admin users. These allow the usage of storage in the server (Data uploads) and computational power based on expensive GPUs that are needed in order to Train and Finetune an engine. Besides this, Admin is allowed to see and manage users, processes and monitor server usage.

### Data (corpora upload and download)

Besides all the nice features described for Data in the Basic Features section, Experts and Admins have a full section to upload new corpora to the Data libraries, either for their own or to be shared with others. Uploading can be done for up to 2GB of text in various shapes (individual files, one file) or formats (TXT for individual files, TSV and TMX for single ones).

<img alt="ProMut Data section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/data.png" width=600 />

Additionally, all users except Beginners will be able to download parallel corpora directly from the OPUS API, by selecting a language pair and browsing the available datasets from OPUS. The downloaded datasets will be linked to the user who downloaded them, will be shuffled to a maximum of 2.5 million parallel sentences, and will be automatically shared for all other users to grab. In order to be storage efficient, a dataset will not be downloadable again unless it is deleted by the user or an Admin.

### Engines (pretrained engine download)

Users will be able to download pre-trained models from the OPUS API. The models are preprocessed after downloading and will not have the same folder/file structure as if directly downloaded form OPUS. 

The downloaded OPUS models will be made directly available for all users to grab except Beginners, however as they are not linked to any specific user, only admins will be allowed to delete them. The grabbed models will be available for finetuning, inspecting and translating.

### Train

This feature is an advanced feature for Experts, Researchers and Admins to be able to train neural machine translation engines using ProMut. Users will need to set up engine details, configuration parameters and select corpora for training a particular system.

<img alt="ProMut Train section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/train.png" width=600 />

Once launched, the system will let users train and plot a live training log with all settings, parameters and intermediate training results being updated during the training process. Even energy consumption will be computed and shown to users. In the end, the system will produce a training log with all this information, accessible through the Engines section. It will allow the user its inspection, and some other actions as computing metrics on a test corpus or resume the training.

<img alt="ProMut Train console" src="https://github.com/Prompsit/ProMut/raw/master/wiki/console.png" width=600 />
<img alt="ProMut Train log" src="https://github.com/Prompsit/ProMut/raw/master/wiki/log.png" width=600 />

Training times allowed depend on the user role. Experts will only be allowed to train with a maximum of 500.000 sentences, and for a maximum of 1 hour (each training resume will be of 1 hour as well). Researchers and Admins will have this time increased to a maximum of 10 hours and 2.5 million sentences.

### Finetuning

Users will be able to finetune engines downloaded (and grabbed) from OPUS. This section and subsequent finetuning/training works exactly the same way as the Train section, however only some parameters will be allowed to be configured.

### Admin

Finally, some options for only Admin profiles have also been implemented. 

The first one allows to manage users in ProMut. Admins are allowed to see some basic information, delete users or change their profile role:

<img alt="ProMut Admin Users section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/admin_users.png" width=600 />

They can also select multiple users to delete or change their roles at the same time, useful for new classes.

The second option allows to monitor server usage (hard drive, ram, CPU and GPU usage) and
system processes:

<img alt="ProMut Admin System section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/admin_system.png" width=600 />

And the third option allows to see ongoing trainings and be able to stop them:

<img alt="ProMut Admin Instances section" src="https://github.com/Prompsit/ProMut/raw/master/wiki/admin_instances.png" width=600 />
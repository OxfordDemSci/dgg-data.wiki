Main function

The collection target queue is setup and the collection started.
https://github.com/ianknowles/dgg-data/blob/d0a5620b9281e5eba1cb5b64aaf69c7a43552885/data/dgg-data-python/collect.py#L26-L28

The calls to predict here begin the analysis pipeline stages.
https://github.com/ianknowles/dgg-data/blob/d0a5620b9281e5eba1cb5b64aaf69c7a43552885/data/dgg-data-python/collect.py#L30-L31

Once the analysis is completed successfully the index file is updated, this is read by the website frontend to provide the list of available analyses.
https://github.com/ianknowles/dgg-data/blob/d0a5620b9281e5eba1cb5b64aaf69c7a43552885/data/dgg-data-python/collect.py#L33-L36
# Topical Knowledge Cell Enterprise

Use this package to run one independently managed topical knowledge cell.
Its owner chooses the topic and providers, assigns ownership, decides what to disclose, and accepts receipts that identify the selected sources.
The cell keeps its definition and receipts.

Keep topic content and provider code outside the package.
Use separate services for notebook creation authorized by emsenn, NotebookLM, source updates, discovery, reports, brokerage, RMN identity, and RWIL/RDF storage.
If the owner chooses an optional service for the topic, call it through its interface.
Keep its implementation with the provider.

The package has no permission to search for sources, create or change resources, generate content, publish, pay, select suppliers, or copy their code.

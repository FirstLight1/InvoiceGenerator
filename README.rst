================
InvoiceGenerator
================

Changes from upstream
=====================

This fork of ``InvoiceGenerator`` adds Slovak invoice formatting, payment QR options, credit notes and configurable titles. The package name is shared with upstream. Install this checkout in a virtual environment to use these additions.

.. code-block:: sh

    git clone https://github.com/FirstLight1/InvoiceGenerator.git
    cd InvoiceGenerator
    python -m pip install .

* Set ``invoice.title`` to customize the heading. Long descriptions wrap in the item table.
* Set ``invoice.qr_payment_amount`` or ``invoice.qr_due_date`` to override payment details. Check the QR amount separately from the invoice total.
* Use ``CreditNote`` from ``InvoiceGenerator.api`` and set ``original_number`` to identify the original invoice. The class negates item prices automatically.
* See the `Slovak example <test_slovak_translation.py>`_ and `invoice with a note <test_note.py>`_. Check the output paths before running examples. The Slovak example uses a machine-specific absolute path.

Before releasing a change, render an invoice with and without VAT, a multipage order with long descriptions, and a credit note. Verify totals, accented characters, page breaks and the payment details on the QR code.

Upstream reference
==================

The original library supports PDF and XML for the Pohoda accounting system. PDF rendering uses ReportLab. The following example illustrates the original layout.

.. image:: example_with_vat.png
   :alt: Sample invoice with VAT
   :width: 50%

Historical upstream installation instructions::

	python setup.py install


Documentation
-------------

Complete documentation is available on
`Read The Docs <http://readthedocs.org/docs/InvoiceGenerator/>`_.


Example
=======

Basic API
---------

Define invoice data first::

	import os

	from tempfile import NamedTemporaryFile

	from InvoiceGenerator.api import Invoice, Item, Client, Provider, Creator

	# choose english as language
	os.environ["INVOICE_LANG"] = "en"

	client = Client('Client company')
	provider = Provider('My company', bank_account='2600420569', bank_code='2010')
	creator = Creator('John Doe')

	invoice = Invoice(client, provider, creator)
	invoice.currency_locale = 'en_US.UTF-8'
	invoice.add_item(Item(32, 600, description="Item 1"))
	invoice.add_item(Item(60, 50, description="Item 2", tax=21))
	invoice.add_item(Item(50, 60, description="Item 3", tax=0))
	invoice.add_item(Item(5, 600, description="Item 4", tax=15))

Note: Due to Python's representational error, write numbers as integer ``tax=10``,
Decimal ``tax=Decimal('10.1')`` or string ``tax='1.2'`` to avoid getting results with
lot of decimal places.

PDF
---

Generate PDF invoice file::

	from InvoiceGenerator.pdf import SimpleInvoice

	pdf = SimpleInvoice(invoice)
	pdf.gen("invoice.pdf", generate_qr_code=True)


Pohoda XML
----------

Generate XML invoice file::

	from InvoiceGenerator.pohoda import SimpleInvoice

	pdf = SimpleInvoice(invoice)
	pdf.gen("invoice.xml")

Note: Pohoda uses three tax rates: none: 0%, low: 15%, high: 21%.
If any item doesn't meet those percentage, the rateVat parameter will
not be set for those items resulting in 0% tax rate.

Only SimpleInvoice is currently supported for Pohoda XML format.


Hacking
=======

Fork the `repository on github <https://github.com/creckx/InvoiceGenerator>`_ and
write code. Make sure to add tests covering your code under `/tests/`. You can
run tests using::

    python setup.py test

Then propose your patch via a pull request.

Documentation is generated from `doc/source/` using `Sphinx
<http://sphinx-doc.org/>`_::

    python setup.py build_sphinx

Then head to `doc/build/html/index.html`.

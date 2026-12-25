# Brazil

Checked in December 2026. This is orientation and not legal advice. Tell the user so when it affects a decision.

- **Who is responsible for the data.** An individual can be the controller, so a validation page needs no company. The privacy page identifies the controller and gives a contact ([LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm), arts. 5 and 9). The host is not the controller.
- **When selling starts.** The site must show the name, the CPF or CNPJ and the address of the seller ([Decree 7.962](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2013/decreto/d7962.htm), art. 2).
- **Prices.** An advertised price can bind the seller (Consumer Defence Code, arts. 30 and 35). Before launch, write "expected price at launch".
- **Other companies' brands.** The owner controls the use of the mark in advertising ([Law 9.279](https://www.planalto.gov.br/ccivil_03/leis/l9279.htm), arts. 131 and 132). Use the plain name where it is needed to explain compatibility, and use logos only with permission. Add a line saying there is no affiliation.
- **Domains.** `.com.br` is registered at Registro.br. Its panel may show no DNSSEC switch. After the name servers change, run `dig DS <domain>` and confirm that the old record is gone, because a stale one stops the site from opening. Allow up to 24 hours.

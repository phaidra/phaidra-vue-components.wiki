phaidra-ui.js
```js
export default {
  defaultinstance: 'phaidra-sandbox.univie.ac.at',
  instances: {
    'phaidra.univie.ac.at': {
      baseurl: 'phaidra.univie.ac.at',
      api: 'https://services.phaidra.univie.ac.at/api',
      solr: 'https://app01.cc.univie.ac.at:8983/solr/phaidra',
      primary: '#1A74B0',
      address: 'Universität Wien | Universitätsring 1 | 1010 Wien',
      phone: '+43-1-4277-0',
      email: 'support.phaidra@univie.ac.at'
    },
    'phaidra-sandbox.univie.ac.at': {
      baseurl: 'phaidra-sandbox.univie.ac.at',
      api: 'https://services-sandbox.phaidra.univie.ac.at/api',
      solr: 'https://app01.cc.univie.ac.at:8983/solr/phaidra_sandbox',
      primary: '#DD4814',
      address: 'Universität Wien | Universitätsring 1 | 1010 Wien',
      phone: '+43-1-4277-0',
      email: 'support.phaidra@univie.ac.at'
    }
  }
}
```
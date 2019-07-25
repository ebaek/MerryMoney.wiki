## HTML
| Request | Action |            Route           |
|:-------:|:------:|:--------------------------:|
|   GET   |  SHOW  | StaticPagesController#root |

## API Endpoints
### USERS
| Request | Action |      Route     |                                  Info                                  |
|:-------:|:------:|:--------------:|:----------------------------------------------------------------------:|
|   GET   |  SHOW  | /api/users/:id | returns the user information with historical transactions and newsfeed |
|   POST  | CREATE |   /api/users   |                              sign up user                              |

### SESSION
| Request |  Action |    Route    |     Info     |
|:-------:|:-------:|:-----------:|:------------:|
|   POST  |  CREATE | api/session |  log user in |
|  DELETE | DESTROY | api/session | log user out |

### COMPANIES
| Request | Action |        Route       |             Info             |
|:-------:|:------:|:------------------:|:----------------------------:|
|   GET   |  SHOW  | /api/companies/:id |  return company information  |
|   POST  | CREATE |   /api/companies   |       create a company       |
|  PATCH  |  EDIT  | /api/companies/:id | edit a company's information |

### WATCHLISTS





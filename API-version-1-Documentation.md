# Pagination

List pages all implement pagination.

Pagination results will include the following:

 * `page`, the current page being displayed
 * `page_size`, number of items per page
 * `num_items`, the total number of items
 * `num_pages`, the total number of pages

Each of these pages will respect the following query string parameters:

 * `page`, the page of results to retrieve
 * `per_page`, the number of items to retrieve in each page

# API Keys

All methods will require an API key.

## Permissions

Not all API keys will have permission to perform all operations. It's envisaged that most API keys won't have access to `PUT`, `POST`, or `DELETE` methods.

# `GET /v1/leagues`

List leagues.

    {
        'page': 1,
        'page_size': 20,
        'num_items': 2,
        'num_pages': 1,
        'leagues': {
            'afl': {
                'id': 'afl',
                'name': 'Australian Football League',
                'url': 'http://api.ft.net/api/v1/leagues/afl',
                'seasons': 'http://api.ft.net/api/v1/leagues/afl/seasons'
            }
            'vfl': {
                'id': 'vfl',
                'name': 'Victorian Football League',
                'url': 'http://api.ft.net/api/v1/leagues/vfl',
                'seasons': 'http://api.ft.net/api/v1/leagues/vfl/seasons'
            }
        }
    }

# `GET /v1/leagues/:league-id`

Get details of a particular league.

    {
        'id': 'afl',
        'name': 'Australian Football League',
        'url': 'http://api.ft.net/api/v1/leagues/afl',
        'seasons': 'http://api.ft.net/api/v1/leagues/afl/seasons',
        'teams': 'http://api.ft.net/api/v1/leagues/afl/teams'
    }

# `POST /v1/leagues`

Create a new league.

The request body should be a JSON object like the following:

    {
        'id': 'sanfl',
        'name': 'South Australian National Football League'
    }

The response will be a 303 redirect to the newly created league.

# `PUT /v1/leagues/:league-id`

Update an existing league.

The request body should be a JSON object like the following:

    {
        'id': 'sanfl',
        'name': 'South Australian National Football League'
    }

The response will be a 303 redirect to the updated league.

# `GET /v1/leagues/:league-id/teams`

Get a list of teams in a league.

    {
        'page': 1,
        'page_size': 20,
        'num_items': 21,
        'num_pages': 2,
        'teams': {
            'carlton': {
                'id': 'carlton',
                'name': 'Carlton',
                'colours': ['navy', 'white'],
                'url': 'http://api.ft.net/api/v1/leagues/afl/teams/carlton',
                'seasons': {
                    '1897': 'http://api.ft.net/api/v1/leagues/afl/seasons/1897/teams/carlton',
                    '1898': 'http://api.ft.net/api/v1/leagues/afl/seasons/1898/teams/carlton',
                    …
                    '2015-nab-cup': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup/teams/carlton',
                    '2015': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup/teams/carlton'
                }
            },
            'richmond': {
                'id': 'richmond',
                'name': 'Richmond',
                'colours': ['yellow', 'black'],
                'url': 'http://api.ft.net/api/v1/leagues/afl/teams/richmond',
                'seasons': {
                    '1885': 'http://api.ft.net/api/v1/leagues/afl/seasons/1885/teams/richmond',
                    '1886': 'http://api.ft.net/api/v1/leagues/afl/seasons/1886/teams/richmond',
                    …
                    '2015-nab-cup': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup/teams/richmond',
                    '2015': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup/teams/richmond'
                }
            },
            …
        }
    }

# `GET /v1/leagues/:league-id/teams/:team-id`

Get details of a team.

    {
        'id': 'carlton',
        'name': 'Carlton',
        'colours': ['navy', 'white'],
        'url': 'http://api.ft.net/api/v1/leagues/afl/teams/carlton',
        'seasons': {
            '1897': 'http://api.ft.net/api/v1/leagues/afl/seasons/1897/teams/carlton',
            '1898': 'http://api.ft.net/api/v1/leagues/afl/seasons/1898/teams/carlton',
            …
            '2015-nab-cup': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup/teams/carlton',
            '2015': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup/teams/carlton'
        }
    }

# `POST /v1/leagues/:league-id/teams`

Create a new team.

The request body should be a JSON object like the following:

    {
        'id': 'tasmania',
        'name': 'Tasmania',
        'colours': ['red', 'yellow', 'white']
    }

The response will be a 303 redirect to the newly created team.

# `PUT /v1/leagues/:league-id/teams/:team-id`

Update an existing team.

The request body should be a JSON object like the following:

    {
        'id': 'kangaroos',
        'name': 'Kangaroos',
        'colours': ['light-blue', 'white']
    }

The response will be a 303 redirect to the updated team.

# `GET /v1/leagues/:league-id/seasons`

Get list of seasons in a league.

    {
        'page': 1,
        'page_size': 20,
        'num_items': 2,
        'num_pages': 1,
        'seasons': {
            '2015-nab-cup': {
                'id': '2015-nab-cup',
                'name': '2015 NAB Cup',
                'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup',
                'games': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015-nab-cup/games'
            }
            '2015': {
                'id': '2015',
                'name': '2015 Premiership Season',
                'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015',
                'games': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/games'
            }
        }
    }

# `GET /v1/leagues/:league-id/seasons/:season-id`

Get details of a particular season.

    {
        'id': '2015',
        'name': '2015 Premiership Season',
        'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015',
        'games': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/games'
    }

# `POST /v1/leagues/:league-id/seasons`

Create a new season.

The request body should be a JSON object like the following:

    {
        'id': '2016-nab-cup',
        'name': '2016 NAB Cup'
    }

The response will be a 303 redirect to the newly created season.

# `PUT /v1/leagues/:league-id/seasons/:season-id`

Update an existing season.

The request body should be a JSON object like the following:

    {
        'id': '2015-premiership',
        'name': '2015 Premiership'
    }

The response will be a 303 redirect to the updated season.

# `GET /v1/leagues/:league-id/seasons/:season-id/games`

List games in a season.

    {
        'page': 1,
        'page_size': 20,
        'num_items': 207,
        'num_pages': 11,
        'games': {
            'carlton-vs-richmond': {
                'id': 'carlton-vs-richmond',
                'start': '2015-04-02 19:20:00+11:00'
                'venue': {
                    'id': 'mcg',
                    'name': 'Melbourne Cricket Ground',
                    'url': 'http://api.ft.net/api/v1/venue/mcg'
                }
                'team_1': {
                    'id': 'carlton',
                    'name': 'Carlton',
                    'colours': ['navy', 'white'],
                    'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/teams/carlton'
                },
                'team_2': {
                    'id': 'richmond',
                    'name': 'Richmond',
                    'colours': ['yellow', 'black'],,
                    'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/teams/richmond'
                },
                'result': {
                    'winner': 'team_2',
                    'team_1_score': {
                        'quarter-time': {'goals': 4, 'behinds': 7, 'total': 31},
                        'half-time': {'goals': 6, 'behinds': 9, 'total': 45},
                        'three-quarter-time': {'goals': 6, 'behinds': 12, 'total': 48},
                        'full-time': {'goals': 11, 'behinds': 12, 'total': 78}
                    }
                    'team_2_score': {
                        'quarter-time': {'goals': 2, 'behinds': 3, 'total': 15},
                        'half-time': {'goals': 7, 'behinds': 10, 'total': 52},
                        'three-quarter-time': {'goals': 9, 'behinds': 13, 'total': 67},
                        'full-time': {'goals': 15, 'behinds': 15, 'total': 105}
                    }
                }
                'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/games/carlton-vs-richmond',
                'season_url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015'
            }
        }
    }

# `GET /v1/leagues/:league-id/seasons/:season-id/games/:game-id`

Get details of a game.

    {
        'id': 'carlton-vs-richmond',
        'start': '2015-04-02 19:20:00+11:00'
        'venue': {
            'id': 'mcg',
            'name': 'Melbourne Cricket Ground',
            'url': 'http://api.ft.net/api/v1/leagues/afl/venues/mcg'
        },
        'history': 'http://api.ft.net/api/v1/leagues/afl/teams/carlton/vs/richmond',
        'team_1': {
            'id': 'carlton',
            'name': 'Carlton',
            'colours': ['navy', 'white'],
            'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/teams/carlton'
        },
        'team_2': {
            'id': 'richmond',
            'name': 'Richmond',
            'colours': ['yellow', 'black'],,
            'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/teams/richmond'
        },
        'result': {
            'winner': 'team_2',
            'team_1_score': {
                'quarter-time': {'goals': 4, 'behinds': 7, 'total': 31},
                'half-time': {'goals': 6, 'behinds': 9, 'total': 45},
                'three-quarter-time': {'goals': 6, 'behinds': 12, 'total': 48},
                'full-time': {'goals': 11, 'behinds': 12, 'total': 78}
            }
            'team_2_score': {
                'quarter-time': {'goals': 2, 'behinds': 3, 'total': 15},
                'half-time': {'goals': 7, 'behinds': 10, 'total': 52},
                'three-quarter-time': {'goals': 9, 'behinds': 13, 'total': 67},
                'full-time': {'goals': 15, 'behinds': 15, 'total': 105}
            }
        }
        'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/games/carlton-vs-richmond',
        'season_url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015'
    }

# `POST /v1/leagues/:league-id/seasons/:season-id/games`

Create a new game.

The request body should be a JSON object like the following:

    {
        'id': 'geelong-vs-collingwood',
        'start': '2015-08-28 19:50:00+10:00'
        'venue_id': 'mcg',
        'team_1_id': 'geelong',
        'team_2_id': 'collingwood'
    }

The response will be a 303 redirect to the newly created game.

# `PUT /v1/leagues/:league-id/seasons/:season-id/games/:game-id`

Update an existing game.

The request body should be a JSON object like the following:

    {
        'start': '2015-09-04 19:20:00+10:00'
        'result': {
            'winner': 'team_2',
            'team_1_score': {
                'quarter-time': {'goals': 4, 'behinds': 7}
                'half-time': {'goals': 6, 'behinds': 9}
                'three-quarter-time': {'goals': 6, 'behinds': 12}
            }
            'team_2_score': {
                'quarter-time': {'goals': 2, 'behinds': 3}
                'half-time': {'goals': 7, 'behinds': 10}
                'three-quarter-time': {'goals': 9, 'behinds': 13}
            }
        }
    }

The response will be a 303 redirect to the updated season.

# `GET /v1/leagues/:league-id/teams/:team-id/vs/:team-id`

Get a list of games between two teams.

    {
        'page': 1,
        'page_size': 20,
        'num_items': 269,
        'num_pages': 14,
        'games': [
            {
                'id': 'carlton-vs-richmond',
                'start': '2015-04-02 19:20:00+11:00'
                'venue': {
                    'id': 'mcg',
                    'name': 'Melbourne Cricket Ground'
                }
                'team_1': {
                    'id': 'carlton',
                    'name': 'Carlton',
                    'colours': ['navy', 'white'],
                    'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/teams/carlton'
                },
                'team_2': {
                    'id': 'richmond',
                    'name': 'Richmond',
                    'colours': ['yellow', 'black'],,
                    'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/teams/richmond'
                },
                'result': {
                    'winner': 'team_2',
                    'team_1_score': 78,
                    'team_1_score_details': {
                        'quarter-time': {'goals': 4, 'behinds': 7, 'total': 31}
                        'half-time': {'goals': 6, 'behinds': 9, 'total': 45}
                        'three-quarter-time': {'goals': 6, 'behinds': 12, 'total': 48}
                        'full-time': {'goals': 11, 'behinds': 12, 'total': 78}
                    }
                    'team_2_score': 105,
                    'team_2_score_details': {
                        'quarter-time': {'goals': 2, 'behinds': 3, 'total': 15}
                        'half-time': {'goals': 7, 'behinds': 10, 'total': 52}
                        'three-quarter-time': {'goals': 9, 'behinds': 13, 'total': 67}
                        'full-time': {'goals': 15, 'behinds': 15, 'total': 105}
                    }
                }
                'url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015/games/carlton-vs-richmond',
                'season_url': 'http://api.ft.net/api/v1/leagues/afl/seasons/2015'
            },
            …
        ]
    }

# `GET /v1/leagues/:league-id/season/:season-id/teams`

Get a list of teams in a season.

    {
        'page': 1,
        'page_size': 20,
        'num_items': 18,
        'num_pages': 1,
        'teams': {
            'carlton': {
                'id': 'carlton',
                'name': 'Carlton',
                'colours': ['navy', 'white'],
                'url': 'http://api.ft.net/api/v1/leagues/afl/season/2015/teams/carlton',
                'fixture': {
                    'carlton-vs-richmond': 'http://api.ft.net/api/v1/leagues/afl/season/2015/teams/carlton-vs-richmond',
                    'westcoast-vs-carlton': 'http://api.ft.net/api/v1/leagues/afl/season/2015/teams/westcoast-vs-carlton',
                    …
                }
            },
            …
        }
    }

# `GET /v1/leagues/:league-id/season/:season-id/teams/:team-id`

Get details about a team in a season.

    {
        'id': 'carlton',
        'name': 'Carlton',
        'colours': ['navy', 'white'],
        'url': 'http://api.ft.net/api/v1/leagues/afl/season/2015/teams/carlton',
        'fixture': {
            'carlton-vs-richmond': 'http://api.ft.net/api/v1/leagues/afl/season/2015/teams/carlton-vs-richmond',
            'westcoast-vs-carlton': 'http://api.ft.net/api/v1/leagues/afl/season/2015/teams/westcoast-vs-carlton',
            …
        }
    }



# `GET /v1/venues`

Get list of venues.

    {
        'page': 1,
        'page_size': 20,
        'num_items': 2,
        'num_pages': 1,
        'venues': {
            'mgc': {
                'id': 'mcg',
                'name': 'Melbourne Cricket Ground',
                'location': {'lon': '37°49′12″S', 'lat': '144°59′0″E'},
                'address': 'Brunton Avenue, Richmond VIC 3002',
                'url': 'http://api.ft.net/api/v1/venues/mcg'
            }
            'eureka': {
                'id': 'eureka',
                'name': 'Eureka Stadium',
                'url': 'http://api.ft.net/api/v1/venues/eureka'
            }
        }
    }

# `GET /v1/venues/:venue-id`

Get details of a particular venue.

    {
        'id': 'mcg',
        'name': 'Melbourne Cricket Ground',
        'location': {'lon': '37°49′12″S', 'lat': '144°59′0″E'},
        'address': 'Brunton Avenue, Richmond VIC 3002',
        'url': 'http://api.ft.net/api/v1/venues/mcg'
    }

# `POST /v1/venues`

Create a new venue.

The request body should be a JSON object like the following:

    {
        'id': 'eureka',
        'name': 'Eureka Stadium'
    }

The response will be a 303 redirect to the newly created venue.

# `PUT /v1/venues/:venue-id`

Update an existing venue.

The request body should be a JSON object like the following:

    {
        'id': 'etihad',
        'name': 'Ethihad Statium'
    }

The response will be a 303 redirect to the updated venue.








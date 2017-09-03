# Securely Generating a Seed

We leave it up to exchanges to securely generate their seeds. Most programming languages have a cryptographically secure enough PRNG (mostly based on `/dev/urandom`) that can be used for generating seeds automatically. Exchanges can also use their own implementations to take additional entropy ([Example Seed Generator](https://github.com/knarz/seedgen)).

### Examples

#### Linux 
`cat /dev/urandom |tr -dc A-Z9|head -c${1:-81}`

#### Mac 
`cat /dev/urandom |LC_ALL=C tr -dc 'A-Z9' | fold -w 81 | head -n 1`
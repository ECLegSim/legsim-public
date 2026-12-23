# LegSim

LegSim is a Ruby on Rails application (a legislative simulation) using MySQL, Redis, and Sidekiq.

## Prerequisites

- [Docker](https://www.docker.com/) with Docker Compose (v2, `docker compose`).
- No local Ruby/MySQL/Redis install is required when using Docker Compose.

Ruby version (from `.ruby-version` / `Gemfile`): **Ruby 3.1.2** (Rails `~> 7.0.4`, MySQL via `mysql2`).

### Native Ruby (not the primary supported path)

The repo includes `.ruby-version` (`3.1.2`), a `Gemfile`, and `bin/setup`, but there is no native Docker-less setup script beyond the stock Rails `bin/setup`. A native run would require Ruby 3.1.2 + Bundler, a running MySQL server, and a running Redis server, and you would need to configure environment/credentials to match `config/database.yml` and `config/initializers/sidekiq.rb`. The Docker Compose setup below is the reproducible way to run this repo.

## Services and ports (from `docker-compose.yml`)

| Service  | Image / role                  | Host port -> container port |
|----------|-------------------------------|-----------------------------|
| `db`     | MySQL 8.0 (`legsim` database) | `3306:3306`                 |
| `redis`  | Redis 7                       | `6379:6379`                 |
| `web`    | Ruby 3.1.2 (Rails/Puma)       | `3000:3000`                 |
| `worker` | Ruby 3.1.2 (Sidekiq)          | (no published port)         |

The `web` and `worker` services mount the repo at `/app` and use a named volume for gems (`bundle_cache`).

## Run with Docker Compose (fresh clone)

Clone the repository and change into the project directory:

```bash
git clone <repository-url>
cd legsim-public
```

Then start the stack from the repository root:

```bash
docker compose up
```

This starts `db` and `redis` (with health checks), then starts `web` and `worker`. On first run the `web`/`worker` containers install system packages and gems (`bundle install`), so startup can take several minutes.

The `web` service command (as defined in `docker-compose.yml`) also:
- normalizes `bin/*` line endings,
- runs `bundle exec rails db:prepare` (creates/prepares the database and runs migrations),
- removes `tmp/pids/server.pid`,
- starts the server with `bundle exec rails server -b 0.0.0.0 -p 3000`.

Once `web` is listening, open:

- http://localhost:3000

To run in the background:

```bash
docker compose up -d
```

To follow logs:

```bash
docker compose logs -f web
docker compose logs -f worker
```

To stop:

```bash
docker compose down
```

(Add `-v` to also remove the `db_data` and `bundle_cache` volumes.)

## Database

- Database config: `config/database.yml` (MySQL). The compose setup provides `DB_HOST=db`, `DB_USERNAME=root`, `DB_PASSWORD=""`, `DB_NAME=legsim` (and Redis via `REDIS_URL=redis://redis:6379/0`).
- The `web` container runs `bundle exec rails db:prepare` automatically on startup (see `docker-compose.yml`).
- To run database commands manually:

```bash
docker compose exec web bundle exec rails db:prepare
```

`db/seeds.rb` is present but empty (it contains only comments), so `db:seed` / `db:prepare` will not create any usable application data.

## Bootstrap initial test data (required to sign up / log in)

There is no seeded demo data. The app's sign-up and login flow requires existing records:

- **Sign-up** (`/users/sign_up`) requires a **Chamber Authorization Code** (the field is labeled "Chamber Authorization Code (Provided by your course instructor)"). The code must exist in `authorization_codes` and belongs to a Chamber/Course. Registration creates the user under that code's course and creates the matching chamber role.
- **Login** (`/users/sign_in`) requires selecting a **Course** and then signing in with email + password.

A Chamber created through the app/models generates authorization codes for roles (e.g. `Member`, `Administrator`). Because `db/seeds.rb` is empty, you must create initial data yourself. One way is to open a Rails console/runner in the running `web` container and create an Institution, Course, Chamber (which generates authorization codes), and a confirmed user with a chamber role. Example (run in a bash/PowerShell shell; replace the placeholder values with your own):

```bash
docker compose exec -T web bundle exec rails runner "
inst = Institution.find_or_create_by!(name: 'Example University')
course = Course.find_or_create_by!(name: 'Example Course', institution: inst) do |c|
  c.email = 'instructor@example.com'
  c.time_zone = 'Pacific Time (US & Canada)'
  c.start_at = 1.day.ago
  c.finish_at = 6.months.from_now
  c.archive_at = 7.months.from_now
  c.payment_option = 'Prepaid'
end

chamber = course.chambers.first || Chamber.create!(
  name: 'Example Chamber',
  course: course,
  scenerio: 'us_senate'
)

member_code = chamber.authorization_codes.find_by!(chamber_role_type: 'Member')

user = User.find_or_initialize_by(email: 'testuser@example.com', course: course)
if user.new_record?
  user.first_name = 'Test'
  user.last_name = 'User'
  user.password = 'password123'
  user.password_confirmation = 'password123'
  user.skip_confirmation!
  user.save!
  Member.create!(
    user: user,
    chamber: chamber,
    first_name: user.first_name,
    last_name: user.last_name
  )
end
user.update!(last_chamber_id: chamber.id, confirmed_at: Time.current)

puts 'SIGN_UP_REGISTRATION_CODE=' + member_code.code
puts 'COURSE=' + course.title
puts 'LOGIN_EMAIL=' + user.email
"
```

Notes:
- The printed `SIGN_UP_REGISTRATION_CODE` is the value to enter as the "Chamber Authorization Code" on the sign-up page; the printed course is the one to select on the login page, and `LOGIN_EMAIL` (with the password you set above) is the ready-to-log-in confirmed user.
- Creating a `Chamber` loads its scenario data from `config/scenerios/` (the example above uses the `us_senate` scenario, which exists in the repo). Pick values appropriate for your local setup.
- All test/bootstrap credentials, authorization codes, and example users shown here are for **local development only** — do not use them on a deployed instance.

## Running the test suite

The test suite uses RSpec (`spec/` directory; `bin/rspec` is present). Run it inside the `web` container (ensure the `db` service is running; `docker compose up -d db redis` is enough to provide dependencies):

```bash
docker compose run --rm web bash -lc "bundle install && sed -i 's/\r$//' bin/* && bundle exec rails db:prepare && bundle exec rspec"
```

Or, if the `web` container is already running and set up:

```bash
docker compose exec web bundle exec rspec
```

## Configuration notes

- `config/credentials.yml.example` documents the expected credentials shape (mail/db/elavon/`secret_key_base`). No `config/master.key` / `config/credentials.yml.enc` is included in a fresh clone.
- Email is configured as SMTP in `config/application.rb` (and development raises delivery errors), so real mail delivery requires valid mail configuration/credentials.

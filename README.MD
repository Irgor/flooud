# Flooud

Personal cloud storage with video streaming. You upload any file, and if it is a video it gets converted to several qualities and streams back like on any video site.

The code still says `floud`, that was the first name.

## How a video goes from upload to play

1. The API streams the upload to S3 storage and saves a row in Postgres.
2. If it is a video, a job goes to a queue.
3. A worker picks the job, reads the video with `ffprobe` and creates one row for each quality.
4. `ffmpeg` converts them one by one: 480p, 720p, 1080p and 2160p, never above the original.
5. The player loads a playlist that lists only the finished qualities.

## Some decisions I made

**You can watch before everything is ready.** As soon as 480p is done the video plays. The other qualities show up when they finish.

**One quality failing does not kill the others.** Each quality has its own status. When the job runs again it skips the ones that are ready.

**The API does not send the video itself.** It gives temporary signed links and the browser gets the video from the storage. The API stays free for other things.

**The quality comes from the short side of the video.** A phone video is vertical, so looking only at the height would give the wrong quality.

**Login built by hand, to learn how it works.** Passwords use argon2. The session token is random and only its hash is saved, so a leaked database does not leak sessions. Login does the same password check when the email does not exist, so the response time does not tell who has an account.

## Stack

- **Front end:** Angular 22, Tailwind 4, hls.js
- **API:** Node, TypeScript, Fastify 5
- **Worker:** BullMQ and ffmpeg
- **Data:** Postgres with Drizzle, Redis, Garage (S3 compatible)
- **Repo:** monorepo with npm workspaces, Docker Compose for development

## Not done yet

- [ ] Files per user: today every logged in user sees all the files
- [ ] Real tests
- [ ] CI and deploy
- [ ] Keep the shape of vertical videos (today everything becomes 16:9)

## How I use AI here

I write the code. AI explains things and reviews what I did. The rules it follows are in `CLAUDE.md`.

---

Built by [Igor Nascimento](https://github.com/Irgor)
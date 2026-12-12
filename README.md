# Chuwa Training

Assignment submission repo. Put coding homework under `Coding/` and short-answer questions under `ShortQuestions/`.

```
.
├── Coding/           # coding assignments (e.g. Coding/hw1/...)
└── ShortQuestions/   # written answers (e.g. ShortQuestions/hw1.md)
```

## How to submit your assignments using this repo

### Step 1: Fork this repo

Students **must fork** this repository to their own GitHub account first.

Click **Fork** on the top-right corner of this repo.

### Step 2: Clone *your forked repo*

```bash
cd your_work_dir
git clone https://github.com/<your_github_username>/chuwa92126.git
cd chuwa92126
```

(Optional but recommended) Add the original repo as upstream:

```bash
git remote add upstream https://github.com/KKKTT-cyk/chuwa92126.git
```

### Step 3: Create your own master branch

Create a personal master branch in your fork:

```bash
git checkout -b firstName_lastName/master
git push origin firstName_lastName/master
```

### Step 4: Create a homework feature branch

For each homework, create a new branch from your own master branch:

```bash
git checkout firstName_lastName/master
git checkout -b firstName_lastName/hw1
```

> **Branch names matter.** The submissions table below is generated automatically from the branch name,
> so it must be `firstName_lastName/hwN` (e.g. `tingyu_chang/hw3`). Other names may not be counted.

Work on your assignment, then commit and push:

```bash
git add .
git commit -m "Finish HW1"
git push origin firstName_lastName/hw1
```

### Step 5: Raise a Pull Request (PR)

1. Go to your fork on GitHub.
2. Click **Compare & pull request** (or **Pull requests → New pull request**).
3. Set the branches:
   - **base repository**: `KKKTT-cyk/chuwa92126`, **base**: `main`
   - **head repository**: `<your_github_username>/chuwa92126`, **compare**: `firstName_lastName/hw1`
4. Title the PR `firstName_lastName hw1` and click **Create pull request**.

## HW Submissions

Updated automatically by [`.github/workflows/submissions.yml`](.github/workflows/submissions.yml) whenever a PR is opened, closed or edited. Do not edit this table by hand.

<!-- SUBMISSIONS:START -->
| GitHub | Student Name | HW | PR Status | Submitted At | PR URL |
|--------|--------------|----|-----------|--------------|--------|
| allenk416 | Yan Zhang | hw1 | open | 2026-09-24 11:01:47 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/8) |
| allenk416 | Yan Zhang | hw2 | open | 2026-09-29 00:29:23 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/45) |
| allenk416 | Yan Zhang | hw3 | open | 2026-09-29 00:29:34 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/46) |
| allenk416 | Yan Zhang | hw4 | open | 2026-10-01 23:41:21 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/57) |
| allenk416 | Yan Zhang | hw5 | open | 2026-10-06 00:29:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/76) |
| allenk416 | Yan Zhang | hw6 | open | 2026-10-09 00:11:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/92) |
| allenk416 | Yan Zhang | hw7 | open | 2026-10-13 01:01:26 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/115) |
| allenk416 | Yan Zhang | hw8 | open | 2026-10-15 21:56:58 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/130) |
| allenk416 | Yan Zhang | hw9 | open | 2026-10-19 23:00:10 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/151) |
| allenk416 | Yan Zhang | hw10 | open | 2026-10-22 23:15:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/164) |
| Ericsayhelloworld | Sicheng Xue | hw1 | open | 2026-09-24 02:16:10 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/5) |
| Ericsayhelloworld | Sicheng Xue | hw2 | open | 2026-09-25 19:05:38 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/16) |
| Ericsayhelloworld | Sicheng Xue | hw3 | open | 2026-09-28 18:19:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/26) |
| Ericsayhelloworld | Sicheng Xue | hw4 | open | 2026-09-30 01:40:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/50) |
| Ericsayhelloworld | Sicheng Xue | hw5 | open | 2026-10-04 23:46:34 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/63) |
| Ericsayhelloworld | Sicheng Xue | hw6 | open | 2026-10-08 23:06:27 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/89) |
| Ericsayhelloworld | Sicheng Xue | hw7 | open | 2026-10-09 19:19:40 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/95) |
| Ericsayhelloworld | Sicheng Xue | hw8 | open | 2026-10-12 22:16:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/109) |
| Ericsayhelloworld | Sicheng Xue | hw9 | open | 2026-10-15 00:51:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/124) |
| Ericsayhelloworld | Sicheng Xue | hw10 | open | 2026-10-19 22:09:27 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/149) |
| Ericsayhelloworld | Sicheng Xue | hw11 | open | 2026-10-22 23:29:54 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/166) |
| Ericsayhelloworld | Sicheng Xue | hw12 | open | 2026-10-27 00:08:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/183) |
| Ericsayhelloworld | Sicheng Xue | hw13 | open | 2026-10-27 19:15:14 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/194) |
| Ericsayhelloworld | Sicheng Xue | hw14 | open | 2026-10-28 22:52:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/199) |
| Ericsayhelloworld | Sicheng Xue | hw15 | open | 2026-11-03 00:06:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/222) |
| Ericsayhelloworld | Sicheng Xue | hw16 | open | 2026-11-05 23:29:19 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/233) |
| Ericsayhelloworld | Sicheng Xue | hw17 | open | 2026-11-05 23:32:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/234) |
| Ericsayhelloworld | Sicheng Xue | hw18 | open | 2026-11-11 23:56:32 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/247) |
| Ericsayhelloworld | Sicheng Xue | hw19 | open | 2026-11-19 01:26:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/270) |
| Ericsayhelloworld | Sicheng Xue | hw20 | open | 2026-11-19 18:40:22 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/273) |
| Ericsayhelloworld | Sicheng Xue | hw21 | open | 2026-11-23 23:53:32 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/289) |
| esteng24 | Chenye Wu | hw1 | open | 2026-09-24 23:13:26 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/11) |
| esteng24 | Chenye Wu | hw2 | open | 2026-09-28 21:16:59 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/32) |
| esteng24 | Chenye Wu | hw3 | open | 2026-09-28 21:06:06 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/29) |
| esteng24 | Chenye Wu | hw4 | open | 2026-10-01 23:09:02 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/56) |
| esteng24 | Chenye Wu | hw5 | open | 2026-10-05 22:48:01 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/73) |
| esteng24 | Chenye Wu | hw6 | open | 2026-10-05 23:04:05 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/74) |
| esteng24 | Chenye Wu | hw7 | open | 2026-10-08 23:43:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/90) |
| esteng24 | Chenye Wu | hw8 | open | 2026-10-12 23:39:26 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/113) |
| esteng24 | Chenye Wu | hw9 | open | 2026-10-12 23:50:45 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/114) |
| esteng24 | Chenye Wu | hw10 | open | 2026-10-15 22:43:26 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/131) |
| esteng24 | Chenye Wu | hw11 | open | 2026-10-19 23:18:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/152) |
| esteng24 | Chenye Wu | hw12 | open | 2026-10-22 23:46:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/167) |
| esteng24 | Chenye Wu | hw13 | open | 2026-10-26 22:38:52 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/180) |
| esteng24 | Chenye Wu | hw14 | open | 2026-10-26 22:43:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/181) |
| esteng24 | Chenye Wu | hw15 | open | 2026-11-02 23:17:23 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/219) |
| esteng24 | Chenye Wu | hw16 | open | 2026-11-02 23:21:12 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/220) |
| esteng24 | Chenye Wu | hw17 | open | 2026-11-24 00:53:49 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/291) |
| esteng24 | Chenye Wu | hw18 | open | 2026-11-24 00:58:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/293) |
| esteng24 | Chenye Wu | hw19 | open | 2026-11-24 01:05:38 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/294) |
| esteng24 | Chenye Wu | hw20 | open | 2026-11-24 01:12:52 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/295) |
| Irenezhangtt | Yutong Zhang | hw1 | open | 2026-09-25 21:13:59 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/19) |
| Irenezhangtt | Yutong Zhang | hw2 | open | 2026-09-25 21:12:59 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/18) |
| Irenezhangtt | Yutong Zhang | hw3 | open | 2026-09-26 21:10:03 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/21) |
| Irenezhangtt | Yutong Zhang | hw4 | open | 2026-10-02 00:30:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/60) |
| Irenezhangtt | Yutong Zhang | hw5 | open | 2026-10-06 01:11:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/77) |
| Irenezhangtt | Yutong Zhang | hw6 | open | 2026-10-08 23:51:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/91) |
| Irenezhangtt | Yutong Zhang | hw7 | open | 2026-10-10 06:59:21 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/100) |
| Irenezhangtt | Yutong Zhang | hw8 | open | 2026-10-14 00:17:54 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/121) |
| Irenezhangtt | Yutong Zhang | hw9 | open | 2026-10-20 01:16:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/154) |
| Irenezhangtt | Yutong Zhang | hw10 | open | 2026-10-20 19:47:52 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/155) |
| Irenezhangtt | Yutong Zhang | hw11 | open | 2026-10-24 00:02:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/169) |
| Irenezhangtt | Yutong Zhang | hw12 | open | 2026-10-27 00:25:57 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/186) |
| Irenezhangtt | Yutong Zhang | hw13 | open | 2026-10-31 22:34:09 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/210) |
| Irenezhangtt | Yutong Zhang | hw14 | open | 2026-11-16 23:26:28 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/262) |
| Irenezhangtt | Yutong Zhang | hw15 | open | 2026-11-16 23:26:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/263) |
| Irenezhangtt | Yutong Zhang | hw16 | open | 2026-11-16 23:27:27 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/264) |
| Irenezhangtt | Yutong Zhang | hw17 | open | 2026-11-16 23:27:38 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/265) |
| Irenezhangtt | Yutong Zhang | hw18 | open | 2026-11-29 20:57:23 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/299) |
| Irenezhangtt | Yutong Zhang | hw19 | open | 2026-11-29 20:59:45 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/300) |
| Irenezhangtt | Yutong Zhang | hw20 | open | 2026-11-29 20:48:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/298) |
| IShinji | Hongquan Zou | hw1 | open | 2026-09-24 23:45:07 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/12) |
| IShinji | Hongquan Zou | hw2 | open | 2026-09-28 23:19:06 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/39) |
| IShinji | Hongquan Zou | hw3 | open | 2026-09-29 00:07:00 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/41) |
| IShinji | Hongquan Zou | hw4 | open | 2026-10-02 00:29:02 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/59) |
| IShinji | Hongquan Zou | hw5 | open | 2026-10-05 21:55:19 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/68) |
| IShinji | Hongquan Zou | hw6 | open | 2026-10-05 21:58:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/69) |
| IShinji | Hongquan Zou | hw7 | open | 2026-10-13 21:58:07 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/118) |
| IShinji | Hongquan Zou | hw8 | open | 2026-10-13 21:58:10 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/119) |
| IShinji | Hongquan Zou | hw9 | open | 2026-10-19 21:43:59 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/146) |
| IShinji | Hongquan Zou | hw10 | open | 2026-10-19 22:21:36 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/150) |
| IShinji | Hongquan Zou | hw11 | open | 2026-10-27 03:34:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/189) |
| IShinji | Hongquan Zou | hw12 | open | 2026-10-27 04:03:46 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/190) |
| IShinji | Hongquan Zou | hw13 | open | 2026-10-27 04:41:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/191) |
| IShinji | Hongquan Zou | hw14 | open | 2026-11-06 01:37:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/237) |
| IShinji | Hongquan Zou | hw15 | open | 2026-11-06 01:38:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/238) |
| IShinji | Hongquan Zou | hw16 | open | 2026-11-06 01:39:04 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/239) |
| IShinji | Hongquan Zou | hw17 | open | 2026-11-06 01:39:37 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/240) |
| IShinji | Hongquan Zou | hw18 | open | 2026-11-14 04:44:04 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/257) |
| IShinji | Hongquan Zou | hw19 | open | 2026-11-21 01:26:47 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/279) |
| IShinji | Hongquan Zou | hw20 | open | 2026-11-21 01:26:50 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/280) |
| IShinji | Hongquan Zou | hw21 | open | 2026-11-23 06:46:53 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/286) |
| iychi | Iyu Lin | hw1 | open | 2026-09-28 22:06:31 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/37) |
| iychi | Iyu Lin | hw2 | open | 2026-09-28 22:27:42 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/38) |
| iychi | Iyu Lin | hw3 | open | 2026-09-29 00:30:56 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/47) |
| iychi | Iyu Lin | hw4 | open | 2026-10-02 00:20:31 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/58) |
| iychi | Iyu Lin | hw5 | open | 2026-10-05 22:46:27 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/72) |
| iychi | Iyu Lin | hw6 | open | 2026-10-09 00:27:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/93) |
| iychi | Iyu Lin | hw7 | open | 2026-10-14 06:34:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/122) |
| iychi | Iyu Lin | hw8 | open | 2026-10-15 06:47:50 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/126) |
| iychi | Iyu Lin | hw9 | open | 2026-10-15 18:28:50 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/129) |
| iychi | Iyu Lin | hw10 | open | 2026-10-20 00:27:28 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/153) |
| iychi | Iyu Lin | hw11 | open | 2026-10-22 23:29:19 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/165) |
| iychi | Iyu Lin | hw12 | open | 2026-10-26 23:34:53 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/182) |
| iychi | Iyu Lin | hw13 | open | 2026-10-29 23:53:59 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/206) |
| iychi | Iyu Lin | hw14 | open | 2026-10-30 00:13:45 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/207) |
| iychi | Iyu Lin | hw15 | open | 2026-11-02 23:51:47 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/221) |
| iychi | Iyu Lin | hw16 | open | 2026-11-05 21:48:33 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/229) |
| iychi | Iyu Lin | hw17 | open | 2026-11-05 22:24:06 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/230) |
| iychi | Iyu Lin | hw18 | open | 2026-11-14 01:00:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/256) |
| iychi | Iyu Lin | hw19 | open | 2026-11-24 00:13:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/290) |
| iychi | Iyu Lin | hw20 | open | 2026-11-24 00:56:16 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/292) |
| jane0x5a | Jie Zhang | hw1 | open | 2026-09-24 00:44:49 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/3) |
| jane0x5a | Jie Zhang | hw2 | open | 2026-09-28 18:40:49 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/27) |
| jane0x5a | Jie Zhang | hw3 | open | 2026-09-28 18:41:50 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/28) |
| jane0x5a | Jie Zhang | hw4 | open | 2026-10-01 01:03:36 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/52) |
| jane0x5a | Jie Zhang | hw5 | open | 2026-10-05 18:47:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/66) |
| jane0x5a | Jie Zhang | hw6 | open | 2026-10-08 21:31:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/88) |
| jane0x5a | Jie Zhang | hw7 | open | 2026-10-12 20:45:34 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/107) |
| jane0x5a | Jie Zhang | hw8 | open | 2026-10-12 20:50:19 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/108) |
| jane0x5a | Jie Zhang | hw9 | open | 2026-10-15 17:08:31 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/128) |
| jane0x5a | Jie Zhang | hw10 | open | 2026-10-19 22:02:24 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/148) |
| jane0x5a | Jie Zhang | hw11 | open | 2026-10-21 23:49:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/159) |
| jane0x5a | Jie Zhang | hw12 | open | 2026-10-26 18:22:22 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/175) |
| jane0x5a | Jie Zhang | hw13 | open | 2026-10-26 18:21:34 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/174) |
| jane0x5a | Jie Zhang | hw14 | open | 2026-10-29 20:27:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/203) |
| jane0x5a | Jie Zhang | hw15 | open | 2026-11-02 22:20:06 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/216) |
| jane0x5a | Jie Zhang | hw16 | open | 2026-11-02 22:21:56 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/217) |
| jane0x5a | Jie Zhang | hw17 | open | 2026-11-05 23:01:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/232) |
| jane0x5a | Jie Zhang | hw18 | open | 2026-11-12 18:10:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/251) |
| jane0x5a | Jie Zhang | hw19 | open | 2026-11-16 21:01:42 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/259) |
| jane0x5a | Jie Zhang | hw20 | open | 2026-11-19 19:07:55 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/274) |
| jane0x5a | Jie Zhang | hw21 | open | 2026-11-23 19:43:04 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/287) |
| lantshoe | Jie Yu | hw1 | open | 2026-09-24 02:59:21 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/6) |
| lantshoe | Jie Yu | hw2 | open | 2026-09-28 21:14:53 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/30) |
| lantshoe | Jie Yu | hw3 | open | 2026-09-28 21:15:50 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/31) |
| lantshoe | Jie Yu | hw4 | open | 2026-10-05 22:40:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/71) |
| lantshoe | Jie Yu | hw5 | open | 2026-10-08 18:40:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/87) |
| lantshoe | Jie Yu | hw6 | open | 2026-10-12 03:26:42 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/101) |
| lantshoe | Jie Yu | hw7 | open | 2026-10-12 03:27:17 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/102) |
| lantshoe | Jie Yu | hw8 | open | 2026-10-19 21:27:12 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/144) |
| lantshoe | Jie Yu | hw9 | open | 2026-10-19 21:27:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/145) |
| lantshoe | Jie Yu | hw10 | open | 2026-10-26 17:14:28 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/173) |
| lantshoe | Jie Yu | hw11 | open | 2026-10-26 21:29:56 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/178) |
| lantshoe | Jie Yu | hw12 | open | 2026-10-28 00:42:02 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/195) |
| lantshoe | Jie Yu | hw13 | open | 2026-11-12 05:58:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/249) |
| lantshoe | Jie Yu | hw14 | open | 2026-11-21 06:14:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/282) |
| lantshoe | Jie Yu | hw15 | open | 2026-11-21 06:12:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/281) |
| MarlonZhang | Xudong Zhang | hw2 | open | 2026-09-29 00:15:42 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/42) |
| MarlonZhang | Xudong Zhang | hw4 | open | 2026-10-07 03:45:14 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/79) |
| MarlonZhang | Xudong Zhang | hw6 | open | 2026-10-09 02:23:33 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/94) |
| MarlonZhang | Xudong Zhang | hw7 | open | 2026-10-18 14:06:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/138) |
| MarlonZhang | Xudong Zhang | hw11 | open | 2026-10-21 16:51:28 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/158) |
| MarlonZhang | Xudong Zhang | hw12 | open | 2026-11-03 10:53:30 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/225) |
| mimidamimi | Meixin Wu | hw1 | open | 2026-09-23 18:56:02 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/2) |
| mimidamimi | Meixin Wu | hw2 | open | 2026-09-27 18:59:22 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/23) |
| mimidamimi | Meixin Wu | hw3 | open | 2026-09-29 16:32:44 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/49) |
| mimidamimi | Meixin Wu | hw4 | open | 2026-10-03 20:09:20 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/62) |
| mimidamimi | Meixin Wu | hw5 | open | 2026-10-06 22:35:44 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/78) |
| mimidamimi | Meixin Wu | hw6 | open | 2026-10-09 23:26:40 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/98) |
| mimidamimi | Meixin Wu | hw7 | open | 2026-10-10 06:12:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/99) |
| mimidamimi | Meixin Wu | hw8 | open | 2026-10-13 22:40:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/120) |
| mimidamimi | Meixin Wu | hw9 | open | 2026-10-19 02:17:18 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/140) |
| mimidamimi | Meixin Wu | hw10 | open | 2026-10-20 22:23:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/157) |
| mimidamimi | Meixin Wu | hw11 | open | 2026-10-23 22:40:31 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/168) |
| mimidamimi | Meixin Wu | hw12 | open | 2026-10-24 19:46:34 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/171) |
| mimidamimi | Meixin Wu | hw13 | open | 2026-10-28 01:05:33 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/196) |
| mimidamimi | Meixin Wu | hw14 | open | 2026-11-01 20:55:18 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/211) |
| mimidamimi | Meixin Wu | hw15 | open | 2026-11-01 21:04:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/212) |
| mimidamimi | Meixin Wu | hw16 | open | 2026-11-03 23:30:53 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/227) |
| mimidamimi | Meixin Wu | hw17 | open | 2026-11-12 23:24:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/252) |
| mimidamimi | Meixin Wu | hw18 | open | 2026-11-16 23:25:18 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/261) |
| mimidamimi | Meixin Wu | hw19 | open | 2026-11-17 21:22:38 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/267) |
| mimidamimi | Meixin Wu | hw20 | open | 2026-11-22 00:36:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/283) |
| siwenwu24 | Siwen Wu | hw1 | open | 2026-09-29 00:41:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/48) |
| siwenwu24 | Siwen Wu | hw2 | open | 2026-09-29 00:26:25 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/44) |
| siwenwu24 | Siwen Wu | hw3 | open | 2026-09-29 00:24:32 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/43) |
| siwenwu24 | Siwen Wu | hw4 | open | 2026-10-05 23:36:06 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/75) |
| siwenwu24 | Siwen Wu | hw5 | open | 2026-10-07 04:53:24 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/80) |
| siwenwu24 | Siwen Wu | hw6 | open | 2026-10-07 05:57:18 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/81) |
| siwenwu24 | Siwen Wu | hw7 | open | 2026-10-09 22:18:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/97) |
| siwenwu24 | Siwen Wu | hw8 | open | 2026-10-18 02:29:12 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/135) |
| siwenwu24 | Siwen Wu | hw9 | open | 2026-10-18 05:14:01 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/136) |
| siwenwu24 | Siwen Wu | hw10 | open | 2026-10-18 06:57:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/137) |
| siwenwu24 | Siwen Wu | hw11 | open | 2026-10-24 00:53:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/170) |
| siwenwu24 | Siwen Wu | hw12 | open | 2026-10-27 06:17:59 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/192) |
| siwenwu24 | Siwen Wu | hw13 | open | 2026-10-27 18:54:18 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/193) |
| siwenwu24 | Siwen Wu | hw14 | open | 2026-10-28 03:52:16 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/197) |
| siwenwu24 | Siwen Wu | hw15 | open | 2026-10-28 04:53:52 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/198) |
| siwenwu24 | Siwen Wu | hw16 | open | 2026-11-07 01:41:28 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/241) |
| siwenwu24 | Siwen Wu | hw17 | open | 2026-11-08 05:17:47 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/242) |
| siwenwu24 | Siwen Wu | hw18 | open | 2026-11-08 06:02:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/243) |
| siwenwu24 | Siwen Wu | hw19 | open | 2026-11-20 05:17:00 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/275) |
| siwenwu24 | Siwen Wu | hw20 | open | 2026-11-20 05:17:03 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/276) |
| siwenwu24 | Siwen Wu | hw21 | open | 2026-11-24 07:25:20 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/296) |
| tiffiong | Tiffany Iong | hw1 | open | 2026-09-23 14:04:37 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/1) |
| tiffiong | Tiffany Iong | hw2 | open | 2026-09-28 16:13:54 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/25) |
| tiffiong | Tiffany Iong | hw3 | open | 2026-10-01 21:41:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/55) |
| tiffiong | Tiffany Iong | hw4 | open | 2026-10-05 18:35:16 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/65) |
| tiffiong | Tiffany Iong | hw5 | open | 2026-10-07 22:45:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/85) |
| tiffiong | Tiffany Iong | hw6 | open | 2026-10-12 23:05:10 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/111) |
| tiffiong | Tiffany Iong | hw7 | open | 2026-10-12 23:25:20 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/112) |
| tiffiong | Tiffany Iong | hw8 | open | 2026-10-15 06:26:33 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/125) |
| tiffiong | Tiffany Iong | hw9 | open | 2026-10-19 19:59:49 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/143) |
| tiffiong | Tiffany Iong | hw10 | open | 2026-10-22 22:40:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/163) |
| tiffiong | Tiffany Iong | hw11 | open | 2026-10-26 19:57:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/176) |
| tiffiong | Tiffany Iong | hw12 | open | 2026-10-26 20:02:58 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/177) |
| tiffiong | Tiffany Iong | hw13 | open | 2026-10-29 00:08:56 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/200) |
| tiffiong | Tiffany Iong | hw14 | open | 2026-11-02 04:53:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/213) |
| tiffiong | Tiffany Iong | hw15 | open | 2026-11-02 04:55:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/214) |
| tiffiong | Tiffany Iong | hw16 | open | 2026-11-05 22:53:05 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/231) |
| tiffiong | Tiffany Iong | hw17 | open | 2026-11-12 00:24:03 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/248) |
| tiffiong | Tiffany Iong | hw18 | open | 2026-11-16 21:44:10 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/260) |
| tiffiong | Tiffany Iong | hw19 | open | 2026-11-19 00:02:45 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/269) |
| tiffiong | Tiffany Iong | hw20 | open | 2026-11-23 01:53:03 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/285) |
| VincentSWH | Weihan Song | hw1 | open | 2026-09-24 23:58:18 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/13) |
| VincentSWH | Weihan Song | hw2 | open | 2026-09-28 21:40:53 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/34) |
| VincentSWH | Weihan Song | hw3 | open | 2026-09-28 23:49:25 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/40) |
| VincentSWH | Weihan Song | hw4 | open | 2026-10-02 23:41:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/61) |
| VincentSWH | Weihan Song | hw5 | open | 2026-10-07 10:06:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/83) |
| VincentSWH | Weihan Song | hw6 | open | 2026-10-12 12:44:09 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/104) |
| VincentSWH | Weihan Song | hw7 | open | 2026-10-12 13:59:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/105) |
| VincentSWH | Weihan Song | hw8 | open | 2026-10-13 13:57:16 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/116) |
| VincentSWH | Weihan Song | hw9 | open | 2026-10-15 14:28:43 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/127) |
| VincentSWH | Weihan Song | hw10 | open | 2026-10-16 15:41:46 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/134) |
| VincentSWH | Weihan Song | hw11 | open | 2026-10-19 17:46:40 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/142) |
| VincentSWH | Weihan Song | hw12 | open | 2026-10-22 18:00:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/161) |
| VincentSWH | Weihan Song | hw13 | open | 2026-10-26 22:30:12 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/179) |
| VincentSWH | Weihan Song | hw14 | open | 2026-10-30 06:36:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/208) |
| VincentSWH | Weihan Song | hw15 | open | 2026-10-30 23:54:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/209) |
| VincentSWH | Weihan Song | hw16 | open | 2026-11-06 01:04:20 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/236) |
| VincentSWH | Weihan Song | hw17 | open | 2026-11-09 14:43:30 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/244) |
| VincentSWH | Weihan Song | hw18 | open | 2026-11-12 16:12:14 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/250) |
| VincentSWH | Weihan Song | hw19 | open | 2026-11-13 16:20:44 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/253) |
| VincentSWH | Weihan Song | hw20 | open | 2026-12-11 04:45:00 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/301) |
| wdtt057 | Dengtai Wang | hw1 | open | 2026-09-24 03:41:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/7) |
| wdtt057 | Dengtai Wang | hw2 | open | 2026-09-28 06:12:27 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/24) |
| wdtt057 | Dengtai Wang | hw3 | open | 2026-09-28 22:06:16 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/36) |
| wdtt057 | Dengtai Wang | hw4 | open | 2026-10-01 07:38:18 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/53) |
| wdtt057 | Dengtai Wang | hw5 | open | 2026-10-05 20:20:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/67) |
| wdtt057 | Dengtai Wang | hw6 | open | 2026-10-08 04:03:06 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/86) |
| wdtt057 | Dengtai Wang | hw7 | open | 2026-10-12 05:43:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/103) |
| wdtt057 | Dengtai Wang | hw8 | open | 2026-10-12 19:23:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/106) |
| wdtt057 | Dengtai Wang | hw9 | open | 2026-10-15 23:07:27 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/132) |
| wdtt057 | Dengtai Wang | hw10 | open | 2026-10-19 02:47:35 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/141) |
| wdtt057 | Dengtai Wang | hw11 | open | 2026-10-22 22:11:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/162) |
| wdtt057 | Dengtai Wang | hw12 | open | 2026-10-27 00:15:01 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/184) |
| wdtt057 | Dengtai Wang | hw13 | open | 2026-10-27 00:24:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/185) |
| wdtt057 | Dengtai Wang | hw14 | open | 2026-10-29 21:17:02 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/204) |
| wdtt057 | Dengtai Wang | hw15 | open | 2026-11-02 22:51:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/218) |
| wdtt057 | Dengtai Wang | hw16 | open | 2026-11-13 23:11:10 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/255) |
| wdtt057 | Dengtai Wang | hw17 | open | 2026-11-13 23:08:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/254) |
| wdtt057 | Dengtai Wang | hw18 | open | 2026-11-17 01:21:24 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/266) |
| wdtt057 | Dengtai Wang | hw19 | open | 2026-11-21 00:04:56 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/278) |
| wdtt057 | Dengtai Wang | hw20 | open | 2026-11-23 22:52:44 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/288) |
| YiboDing1998 | Yibo Ding | hw1 | open | 2026-09-24 01:52:27 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/4) |
| YiboDing1998 | Yibo Ding | hw2 | open | 2026-09-27 02:34:44 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/22) |
| YiboDing1998 | Yibo Ding | hw3 | open | 2026-09-28 21:54:41 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/35) |
| YiboDing1998 | Yibo Ding | hw4 | open | 2026-10-01 20:52:51 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/54) |
| YiboDing1998 | Yibo Ding | hw5 | open | 2026-10-05 22:27:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/70) |
| YiboDing1998 | Yibo Ding | hw6 | open | 2026-10-07 07:57:38 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/82) |
| YiboDing1998 | Yibo Ding | hw7 | open | 2026-10-12 22:55:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/110) |
| YiboDing1998 | Yibo Ding | hw8 | open | 2026-10-16 01:48:44 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/133) |
| YiboDing1998 | Yibo Ding | hw9 | open | 2026-10-19 21:57:05 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/147) |
| YiboDing1998 | Yibo Ding | hw10 | open | 2026-10-22 06:23:28 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/160) |
| YiboDing1998 | Yibo Ding | hw11 | open | 2026-10-27 01:21:48 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/187) |
| YiboDing1998 | Yibo Ding | hw12 | open | 2026-10-29 09:27:59 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/201) |
| YiboDing1998 | Yibo Ding | hw13 | open | 2026-10-29 23:33:04 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/205) |
| YiboDing1998 | Yibo Ding | hw14 | open | 2026-11-03 02:56:19 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/223) |
| YiboDing1998 | Yibo Ding | hw15 | open | 2026-11-03 04:22:55 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/224) |
| YiboDing1998 | Yibo Ding | hw16 | open | 2026-11-05 23:55:38 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/235) |
| YiboDing1998 | Yibo Ding | hw17 | open | 2026-11-11 03:41:16 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/246) |
| YiboDing1998 | Yibo Ding | hw18 | open | 2026-11-19 02:01:29 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/271) |
| YiboDing1998 | Yibo Ding | hw19 | open | 2026-11-19 02:14:49 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/272) |
| zhengyicoding | Zhengyi Xu | hw1 | open | 2026-09-24 17:06:57 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/9) |
| zhengyicoding | Zhengyi Xu | hw2 | open | 2026-09-26 03:39:56 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/20) |
| zhengyicoding | Zhengyi Xu | hw3 | open | 2026-09-28 21:30:53 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/33) |
| zhengyicoding | Zhengyi Xu | hw4 | open | 2026-09-30 19:17:12 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/51) |
| zhengyicoding | Zhengyi Xu | hw5 | open | 2026-10-05 00:10:08 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/64) |
| zhengyicoding | Zhengyi Xu | hw6 | open | 2026-10-07 19:09:39 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/84) |
| zhengyicoding | Zhengyi Xu | hw7 | open | 2026-10-09 22:06:56 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/96) |
| zhengyicoding | Zhengyi Xu | hw8 | open | 2026-10-13 19:52:45 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/117) |
| zhengyicoding | Zhengyi Xu | hw9 | open | 2026-10-14 19:23:44 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/123) |
| zhengyicoding | Zhengyi Xu | hw10 | open | 2026-10-18 22:32:46 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/139) |
| zhengyicoding | Zhengyi Xu | hw11 | open | 2026-10-20 22:14:52 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/156) |
| zhengyicoding | Zhengyi Xu | hw12 | open | 2026-10-25 21:04:22 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/172) |
| zhengyicoding | Zhengyi Xu | hw13 | open | 2026-10-27 02:35:12 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/188) |
| zhengyicoding | Zhengyi Xu | hw14 | open | 2026-10-29 18:39:13 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/202) |
| zhengyicoding | Zhengyi Xu | hw15 | open | 2026-11-02 20:53:15 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/215) |
| zhengyicoding | Zhengyi Xu | hw16 | open | 2026-11-03 20:01:58 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/226) |
| zhengyicoding | Zhengyi Xu | hw17 | open | 2026-11-04 00:16:10 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/228) |
| zhengyicoding | Zhengyi Xu | hw18 | open | 2026-11-10 19:49:55 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/245) |
| zhengyicoding | Zhengyi Xu | hw19 | open | 2026-11-15 23:15:32 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/258) |
| zhengyicoding | Zhengyi Xu | hw20 | open | 2026-11-20 22:07:11 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/277) |
| zhengyicoding | Zhengyi Xu | hw21 | open | 2026-11-23 01:17:58 | [link](https://github.com/KKKTT-cyk/chuwa92126/pull/284) |
<!-- SUBMISSIONS:END -->

FROM node:22-alpine

RUN corepack enable

WORKDIR /app

# パッケージ依存関係のキャッシュ利用
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN pnpm install

# ソースコードのコピー
COPY . .

EXPOSE 3000

CMD ["pnpm", "dev"]
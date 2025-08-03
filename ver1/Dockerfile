# 0. ubuntu:22.04をベースにする
FROM ubuntu:22.04

# 1. command_tutorialディレクトリをルートディレクトリに作成して
#    そのなかにfirstvi.txtを作成
RUN mkdir /kadai
RUN touch /kadai/firstvi.txt

# 2. viのインストール
RUN apt update
RUN apt -y install vim
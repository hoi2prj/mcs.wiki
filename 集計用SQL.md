# 参加者数集計用SQL
select
  ps.candi_id,
  c.item,
  count(ps.prop = 1 or null) as maru,
  count(ps.prop = 2 or null) as sankaku,
  count(ps.prop = 3 or null) as batsu
from
  party_status as ps
  inner join candi as c
    on ps.event_id = c.event_id
    and ps.candi_id = c.candi_id
where
  ps.event_id = 'c232ecf591c90fdd47c4f9019c43b379'
group by ps.candi_id;